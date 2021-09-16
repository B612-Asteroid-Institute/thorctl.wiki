This is a little list of useful administrative commands to do different tasks.

## Commonly-used tools in the runbook
These commands rely on the following tools:
 - [jq](https://stedolan.github.io/jq/)
 - [gsutil](https://cloud.google.com/storage/docs/gsutil)
 - [gcloud](https://cloud.google.com/sdk/gcloud)

## Monitor a job's status
### Check how many tasks in a job are still incomplete

```
JOB_ID=some-job-id  # eg '28ea302e-08fe-4cba-ac24-b3755a4d6bf8'

gsutil cat gs://thor_tasks_api/thor_jobs/v1/job-$JOB_ID/manifest.json | jq '.incomplete_tasks | length'
```

### Check how many tasks there are in a job, total


```
JOB_ID=some-job-id  # eg '28ea302e-08fe-4cba-ac24-b3755a4d6bf8'

gsutil cat gs://thor_tasks_api/thor_jobs/v1/job-$JOB_ID/manifest.json | jq '.task_ids | length'
```

## Abort jobs ##

There's no simple way to abort a specific job right now. The best you can do is "nuke it from orbit" - completely delete everything in the queue and kill all the workers. New workers will be spawned if a new job is added to the queue.

### Delete everything in the queue ### 

Use `rabbitmqctl` over SSH:
```
ssh -J asgard.api.b612.ai rabbit.c.moeyens-thor-dev.internal 'sudo rabbitmqctl purge_queue production-tasks'
```

### Delete all the workers ###
You will need the google cloud command-line SDK, `gcloud`. Then:
```
for zone in 'us-west1-a' 'us-west1-b' 'us-west1-c'; do
  gcloud compute instances delete $(gcloud compute instances list --filter 'name:production-tasks-worker-' --zones=$zone --format='get(name)') --zone=$zone
done 
```
You will be prompted to confirm several times with this one ^.

## Debugging

### Enter the container for a running worker

This has two steps: first, SSH onto the worker. Second, docker exec into the container.
```
WORKER_NAME=something_you_define  # eg 'production-tasks-worker-fgousa'
gcloud compute ssh $WORKER_NAME
docker exec -it thor-worker /bin/bash
```

### View the logs of an old worker which is gone

``` 
WORKER_NAME=something_you_define   # eg 'production-tasks-worker-fgousa'
gcloud logging read \
    --format="table(timestamp,jsonPayload.message)" \
    "resource.type=gce_instance AND jsonPayload.instance.name=$WORKER_NAME"
```