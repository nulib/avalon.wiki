## Reasons for Throttling 

**AWS Reasons**

First AWS Elastic Transcoder allows you to post 2 jobs per 1 second, with support for burst periods of 100 requests per second.  If all of a large spreadsheet is queue at once that can exceed the burst allowance, assuming the burst allowance is even available.  If a spreadsheet that had come in right before had used up the burst allowance, even a small spreadsheet could exceed it.  So our default is to throttle at 2 jobs every second (except right now it's lower due to the Modeshape reason below)

For more info on Elastic Transcoder limits, see: https://docs.aws.amazon.com/elastictranscoder/latest/developerguide/limits.html

The second issue that right now Elastic Transcoder can handle 20 jobs at a time.  20 jobs represent a total of ~100 Fedora calls.  The posting of the newly made derivatives (currently 2 quality levels), updating the MasterFile and MediaObject these derivatives are attached to, and some other callbacks.  So we need to throttle the rate at which completed transcodes are fed back into Fedora in the form of derivative creation.

**Modeshape and S3 Reasons**

Hopefully this section goes away soon, but in short see [here](https://github.com/nulib/repodev_planning_and_docs/issues/117).  Long story short more than one write operation to S3 at a time is bad.

So we're throttling at one write every 10 seconds.  

## How Do We Throttle

We throttle using [ActiveJob::TrafficControl](https://github.com/nickelser/activejob-traffic_control).  We've installed it using the method in the README:

1. Adding it to our Gemfile and bundle installing.
1. Updating `application.rb` to let `ActiveJob::TrafficControl` get its hooks into the queue
1. Updating the jobs we want to throttle, for us the jobs are `IngestBatchEntry` and `ActiveEncodeJob::Update` 
1. Adding environment variables to our EC2 instances
1. Deploying the new code

Our specific commit where we added the throttling is [here](https://github.com/nulib/avalon/commit/a448bbc1253f66e513681a9c31c8b883b1bef84c)