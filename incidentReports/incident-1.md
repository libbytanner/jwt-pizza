# Incident: 2026-11-29 10-25-00

## Summary

<!-- > [!NOTE] -->
> Write a summary of the incident in a few sentences. Include what happened, why, the severity of the incident and how long the impact lasted.

November 29 from about 10:15 to 10:24, one user enountered an error ordering jwt-pizzas. The incident was caused by chaos testing of the jwt-pizza application, and completely prevented users from receiving their jwt-pizzas. Only 1 user was affected, experiencing two failed orders. No further impact was noted. 

<!-- ```md
**EXAMPLE**:

Between the hour of {time range of incident, e.g. 15:45 and 16:35} on {DATE}, {NUMBER} users encountered {EVENT SYMPTOMS}. The event was triggered by a {CHANGE} at {TIME OF CHANGE THAT CAUSED THE EVENT}. The {CHANGE} contained {DESCRIPTION OF OR REASON FOR THE CHANGE, such as a change in code to update a system}.

A bug in this code caused {DESCRIPTION OF THE PROBLEM}. The event was detected by {MONITORING SYSTEM}. The team started working on the event by {RESOLUTION ACTIONS TAKEN}. This {SEVERITY LEVEL} incident affected {X%} of users.

There was further impact as noted by {e.g. NUMBER OF SUPPORT TICKETS SUBMITTED, SOCIAL MEDIA MENTIONS, CALLS TO ACCOUNT MANAGERS} were raised in relation to this incident.
```
 -->
## Detection

<!-- > [!NOTE] -->
> When did the team detect the incident? How did they know it was happening? How could we improve time-to-detection? Consider: How would we have cut that time by half?

The incident was detected at 10:22 when the jwt-pizza factory failed to fulfill an order.  

I had just restarted my script to generate traffic, and noticed a response with a 500 status code. 

Because of this, the exact start time of the incident is unknown, but it started at some point between 10:06 and 10:22, when the first failure was detected. 

I was already in the app when the incident occurred so I was able to respond quickly. However, I was also notified shortly with an automated alert, so if I would not have already been looking at the metrics I still would have seen it quickly. 

<!-- ```md
**EXAMPLE**:

This incident was detected when the {ALERT TYPE} was triggered and {TEAM/PERSON} were paged.

Next, {SECONDARY PERSON} was paged, because {FIRST PERSON} didn't own the service writing to the disk, delaying the response by {XX MINUTES/HOURS}.

{DESCRIBE THE IMPROVEMENT} will be set up by {TEAM OWNER OF THE IMPROVEMENT} so that {EXPECTED IMPROVEMENT}.
``` -->

## Impact

<!-- > [!NOTE] -->
> Describe how the incident impacted internal and external users during the incident. Include how many support cases were raised.

For up to 16 minutes, from 10:06 to 10:22, users were unable to order jwt-pizzas. Two users were affected, who experienced a failure from the factory. 

<!-- ```md
**EXAMPLE**:

For {XXhrs XX minutes} between {XX:XX UTC and XX:XX UTC} on {MM/DD/YY}, {SUMMARY OF INCIDENT} our users experienced this incident.

This incident affected {XX} customers (X% OF {SYSTEM OR SERVICE} USERS), who experienced {DESCRIPTION OF SYMPTOMS}.

{XX NUMBER OF SUPPORT TICKETS AND XX NUMBER OF SOCIAL MEDIA POSTS} were submitted.
``` -->

## Timeline

<!-- > [!NOTE] -->
> Detail the incident timeline. We recommend using UTC to standardize for timezones.
> Include any notable lead-up events, any starts of activity, the first known impact, and escalations. Note any decisions or changed made, and when the incident ended, along with any post-impact events of note.

- _10:10_ - New version deployed
- _10:22_ - Script re-started
- _10:22_ - First failed pizza order
- _10:22_ - Second failed pizza order
- _10:22_ - Alert email recieved
- _10:23_ - Visited link from response body
- _10:23_ - Issue resolved
- _10:25_ - Successful pizza order demonstrates problem was fixed. 


<!-- ```md
**EXAMPLE**:
 -->
<!-- All times are UTC.

- _11:48_ - K8S 1.9 upgrade of control plane is finished
- _12:46_ - Upgrade to V1.9 completed, including cluster-auto scaler and the BuildEng scheduler instance
- _14:20_ - Build Engineering reports a problem to the KITT Disturbed
- _14:27_ - KITT Disturbed starts investigating failures of a specific EC2 instance (ip-203-153-8-204)
- _14:42_ - KITT Disturbed cordons the node
- _14:49_ - BuildEng reports the problem as affecting more than just one node. 86 instances of the problem show failures are more systemic
- _15:00_ - KITT Disturbed suggests switching to the standard scheduler
- _15:34_ - BuildEng reports 200 pods failed
- _16:00_ - BuildEng kills all failed builds with OutOfCpu reports
- _16:13_ - BuildEng reports the failures are consistently recurring with new builds and were not just transient.
- _16:30_ - KITT recognize the failures as an incident and run it as an incident.
- _16:36_ - KITT disable the Escalator autoscaler to prevent the autoscaler from removing compute to alleviate the problem.
- _16:40_ - KITT confirms ASG is stable, cluster load is normal and customer impact resolved.
``` -->

## Response

<!-- > [!NOTE] -->
> Who responded to the incident? When did they respond, and what did they do? Note any delays or obstacles to responding.

After receiving an email at 10:22 AM, Libby examined logs that displayed unsuccessful pizza purchases. She found a log for the failed orders, which contained a link to end the chaos. She pasted the link into her browser, ending the chaos, and restoring the pizza factories normal calm state. 

<!-- ```md
**EXAMPLE**:

After receiving a page at {XX:XX UTC}, {ON-CALL ENGINEER} came online at {XX:XX UTC} in {SYSTEM WHERE INCIDENT INFO IS CAPTURED}.

This engineer did not have a background in the {AFFECTED SYSTEM} so a second alert was sent at {XX:XX UTC} to {ESCALATIONS ON-CALL ENGINEER} into the who came into the room at {XX:XX UTC}.
``` -->

## Root cause

<!-- > [!NOTE] -->
> Note the final root cause of the incident, the thing identified that needs to change in order to prevent this class of incident from happening again.

A chaos test caused the pizza factory to go down. 

<!-- ```md
**EXAMPLE**:

A bug in connection pool handling led to leaked connections under failure conditions, combined with lack of visibility into connection state.
``` -->

## Resolution

<!-- > [!NOTE] -->
> Describe how the service was restored and the incident was deemed over. Detail how the service was successfully restored and you knew how what steps you needed to take to recovery.
> Depending on the scenario, consider these questions: How could you improve time to mitigation? How could you have cut that time by half?

By following the link to end chaos, the pizza factory returned to a calm state. After following the link, calls to the service factory begun coming back successful. I knew to take this step by examining the response body from my logs. 

<!-- ```md
**EXAMPLE**:
By Increasing the size of the BuildEng EC3 ASG to increase the number of nodes available to support the workload and reduce the likelihood of scheduling on oversubscribed nodes

Disabled the Escalator autoscaler to prevent the cluster from aggressively scaling-down
Reverting the Build Engineering scheduler to the previous version.
``` -->

## Prevention

<!-- > [!NOTE] -->
> Now that you know the root cause, can you look back and see any other incidents that could have the same root cause? If yes, note what mitigation was attempted in those incidents and ask why this incident occurred again.

No known incidents had the same root cause.
<!-- ```md
**EXAMPLE**:

This same root cause resulted in incidents HOT-13432, HOT-14932 and HOT-19452.
``` -->

## Action items

<!-- > [!NOTE] -->
> Describe the corrective action ordered to prevent this class of incident in the future. Note who is responsible and when they have to complete the work and where that work is being tracked.

The best thing to keep this from affecting actual users would be to do this testing in a development or staging environment. 


<!-- ```md
**EXAMPLE**:

1. Manual auto-scaling rate limit put in place temporarily to limit failures
1. Unit test and re-introduction of job rate limiting
1. Introduction of a secondary mechanism to collect distributed rate information across cluster to guide scaling effects
``` -->
