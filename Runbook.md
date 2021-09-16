# Runbook #

This is a little list of useful administrative commands to do different tasks.

## Aborting jobs ##

There's no simple way to abort a specific job right now. The best you can do is "nuke it from orbit" - completely delete everything in the queue and kill all the workers. New workers will be spawned if a new job is added to the queue.

### Deleting everything in the queue ### 

Use `rabbitmqctl` over SSH:
```
ssh -J asgard.api.b612.ai rabbit.c.moeyens-thor-dev.internal 'sudo rabbitmqctl purge_queue production-tasks'
```

### Deleting all the workers ###
You will need the google cloud command-line SDK, `gcloud`. Then:
```
for zone in 'us-west1-a' 'us-west1-b' 'us-west1-c'; do
  gcloud compute instances delete $(gcloud compute instances list --filter 'name:production-tasks-worker-' --zones=$zone --format='get(name)') --zone=$zone
done 
```
You will be prompted to confirm several times with this one ^.