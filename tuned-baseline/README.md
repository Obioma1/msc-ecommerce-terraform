# Tuned baseline (3 December 2026 supplementary experiment)

These two files replace their counterparts in the repository root to reproduce the tuned EC2 baseline:

- `ec2/user_data.sh`: runs the Flask app under Gunicorn (2 workers, gthread, 8 threads, timeout 30 s) instead of Flask's development server.
- `ec2_autoscaling.tf`: Auto Scaling Group minimum and desired capacity of 2 (instead of 1); maximum remains 3.

The files in the repository root are the original baseline used for the October 2026 tests. To reproduce the December test, copy these two files over the originals before running `terraform apply`.
