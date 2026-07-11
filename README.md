1. Autoscaling

 k8s/production/hpa.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: my-app-hpa
  namespace: production
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: my-app
  minReplicas: 3
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
    - type: Resource
      resource:
        name: memory
        target:
          type: Utilization
          averageUtilization: 80

 k8s/production/vpa.yaml
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: my-app-vpa
  namespace: production
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: my-app
  updatePolicy:
    updateMode: Auto
  resourcePolicy:
    containerPolicies:
      - containerName: my-app
        minAllowed:
          cpu: 100m
          memory: 128Mi
        maxAllowed:
          cpu: 2000m
          memory: 1Gi
        
infra/modules/compute/autoscaling.tf
resource "aws_autoscaling_group" "app" {
  name                = "${var.app_name}-${var.environment}-asg"
  min_size            = var.min_size
  max_size            = var.max_size
  desired_capacity    = var.desired_capacity
  vpc_zone_identifier = var.subnet_ids

  launch_template {
    id      = aws_launch_template.app.id
    version = "$Latest"
  }

  health_check_type         = "ELB"
  health_check_grace_period = 60
}

resource "aws_autoscaling_policy" "scale_up" {
  name                   = "${var.app_name}-${var.environment}-scale-up"
  autoscaling_group_name = aws_autoscaling_group.app.name
  adjustment_type        = "ChangeInCapacity"
  scaling_adjustment     = 1
  cooldown               = 60
}

resource "aws_autoscaling_policy" "scale_down" {
  name                   = "${var.app_name}-${var.environment}-scale-down"
  autoscaling_group_name = aws_autoscaling_group.app.name
  adjustment_type        = "ChangeInCapacity"
  scaling_adjustment     = -1
  cooldown               = 120
}

resource "aws_cloudwatch_metric_alarm" "cpu_high" {
  alarm_name          = "${var.app_name}-${var.environment}-cpu-high"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = 2
  metric_name         = "CPUUtilization"
  namespace           = "AWS/EC2"
  period              = 60
  statistic           = "Average"
  threshold           = 70
  alarm_actions       = [aws_autoscaling_policy.scale_up.arn]
}

resource "aws_cloudwatch_metric_alarm" "cpu_low" {
  alarm_name          = "${var.app_name}-${var.environment}-cpu-low"
  comparison_operator = "LessThanThreshold"
  evaluation_periods  = 2
  metric_name         = "CPUUtilization"
  namespace           = "AWS/EC2"
  period              = 60
  statistic           = "Average"
  threshold           = 30
  alarm_actions       = [aws_autoscaling_policy.scale_down.arn]
}
 k8s/production/pdb.yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: my-app-pdb
  namespace: production
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: my-app

2. Node/zone failure test
   kubectl get nodes -o wide

kubectl cordon <node-name>
kubectl drain <node-name> \
  --ignore-daemonsets \
  --delete-emptydir-data \
  --grace-period=30

kubectl get pods -n production -o wide -w

3. Configuration consolidation

 k8s/production/configmap.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
  namespace: production
data:
  PORT: "3000"
  LOG_FORMAT: "json"
  LOG_LEVEL: "info"
  DB_HOST: "db"
  DB_PORT: "5432"
  DB_NAME: "placemux_prod"

  Audit config consistency:
  kubectl get deployments -n production -o yaml | grep -E "image:|resources:|probes:"
kubectl get configmaps -n production
kubectl get secrets -n production
kubectl describe hpa -n production

4. Load test
 load-test.js
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  stages: [
    { duration: '2m', target: 50  },
    { duration: '5m', target: 100 },
    { duration: '2m', target: 200 },
    { duration: '5m', target: 200 },
    { duration: '2m', target: 0   },
  ],
  thresholds: {
    http_req_duration: ['p(95)<500'],
    http_req_failed:   ['rate<0.001'],
  },
};

export default function () {
  const res = http.get('https://prod.placemux.com/health');
  check(res, {
    'status is 200':      (r) => r.status === 200,
    'response time ok':   (r) => r.timings.duration < 500,
  });
  sleep(1);
}

5. Runbooks

docs/runbooks.md

Pod CrashLoopBackOff
kubectl describe pod <pod-name> -n production
kubectl logs <pod-name> -n production --previous
kubectl get events -n production --sort-by='.lastTimestamp'

Causes:
- App startup error → check logs for exception
- Missing secret/configmap → kubectl get secrets,configmaps -n production
- OOM kill → check memory limits, increase if needed

Fix:
kubectl rollout undo deployment/my-app -n production


 OOMKilled
kubectl describe pod <pod-name> -n production | grep -A5 "Last State"
kubectl top pods -n production

Fix:
kubectl patch deployment my-app -n production \
  -p '{"spec":{"template":{"spec":{"containers":[{"name":"my-app","resources":{"limits":{"memory":"512Mi"}}}]}}}}'


HPA at max replicas — still degraded
kubectl get hpa -n production
kubectl top nodes

Cause: node capacity exhausted
Fix:
aws autoscaling set-desired-capacity \
  --auto-scaling-group-name placemux-prod-asg \
  --desired-capacity <current+2>


Node NotReady
kubectl get nodes
kubectl describe node <node-name> | grep -A10 Conditions

Fix:
kubectl cordon <node-name>
kubectl drain <node-name> --ignore-daemonsets --delete-emptydir-data
aws ec2 terminate-instances --instance-ids <instance-id>


High error rate (>0.1%)
kubectl logs -l app=my-app -n production --tail=200 | grep ERROR
curl https://prod.placemux.com/health
kubectl rollout history deployment/my-app -n production

Fix (bad deploy):
kubectl rollout undo deployment/my-app -n production
kubectl rollout status deployment/my-app -n production


Database unreachable
kubectl exec -it <app-pod> -n production -- nc -zv db 5432
kubectl get pods -n production | grep db
kubectl logs <db-pod> -n production --tail=100

Fix:
kubectl rollout restart statefulset/db -n production


Cert expired / TLS error
kubectl get certificate -n production
kubectl describe certificate -n production

Fix:
kubectl delete secret <tls-secret> -n production
kubectl annotate ingress my-app-ingress cert-manager.io/issuer=letsencrypt-prod -n production

<img width="1536" height="1024" alt="SS1901" src="https://github.com/user-attachments/assets/2ed6a47a-ffa2-4de7-9457-8120c0cb1578" />
