# Incident: 2026-11-29 10-25-00

## Summary

> Write a summary of the incident in a few sentences. Include what happened, why, the severity of the incident and how long the impact lasted.

November 29 from about 10:15 to 10:24, one user enountered an error ordering jwt-pizzas. The incident was caused by chaos testing of the jwt-pizza application, and completely prevented users from receiving their jwt-pizzas. Only 1 user was affected, experiencing two failed orders. No further impact was noted. 


## Detection

> When did the team detect the incident? How did they know it was happening? How could we improve time-to-detection? Consider: How would we have cut that time by half?

The incident was detected at 10:22 when the jwt-pizza factory failed to fulfill an order.  

I had just restarted my script to generate traffic, and noticed a response with a 500 status code. 

Because of this, the exact start time of the incident is unknown, but it started at some point between 10:06 and 10:22, when the first failure was detected. 

I was already in the app when the incident occurred so I was able to respond quickly. However, I was also notified shortly with an automated alert, so if I would not have already been looking at the metrics I still would have seen it quickly. 


## Impact

> Describe how the incident impacted internal and external users during the incident. Include how many support cases were raised.

For up to 16 minutes, from 10:06 to 10:22, users were unable to order jwt-pizzas. Two users were affected, who experienced a failure from the factory. 
s
## Timeline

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


## Response

> Who responded to the incident? When did they respond, and what did they do? Note any delays or obstacles to responding.

After receiving an email at 10:22 AM, Libby examined logs that displayed unsuccessful pizza purchases. She found a log for the failed orders, which contained a link to end the chaos. She pasted the link into her browser, ending the chaos, and restoring the pizza factories normal calm state. 


## Root cause

> Note the final root cause of the incident, the thing identified that needs to change in order to prevent this class of incident from happening again.

A chaos test caused the pizza factory to go down. 

## Resolution

> Describe how the service was restored and the incident was deemed over. Detail how the service was successfully restored and you knew how what steps you needed to take to recovery.
> Depending on the scenario, consider these questions: How could you improve time to mitigation? How could you have cut that time by half?

By following the link to end chaos, the pizza factory returned to a calm state. After following the link, calls to the service factory begun coming back successful. I knew to take this step by examining the response body from my logs. 


## Prevention

> Now that you know the root cause, can you look back and see any other incidents that could have the same root cause? If yes, note what mitigation was attempted in those incidents and ask why this incident occurred again.

No known incidents had the same root cause.

## Action items

> Describe the corrective action ordered to prevent this class of incident in the future. Note who is responsible and when they have to complete the work and where that work is being tracked.

The best thing to keep this from affecting actual users would be to do this testing in a development or staging environment. 
