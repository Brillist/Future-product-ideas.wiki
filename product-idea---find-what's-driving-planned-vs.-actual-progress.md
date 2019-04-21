### Dan Wrote: 

On Fri, Apr 19, 2019 at 11:29 AM Dan Richards <drichards@xfe.ca> wrote:
I have another idea for the product features list…

 

We are trying to come up with a useful format for a three week look-ahead here, so I have had the opportunity for what I would ‘wish’ to see….

 

I can use layouts/filters in P6 (which I would expect our stand-alone product to offer as well) to identify all work active in the prior week, or the next three weeks.  What I would like to be able to show as well would be a planned and actual % progress for the prior week.  I am only interested in looking at this at a summary level, but it would have to be built from activity-level detail anyway, and if there was unusual progress (good or bad), the next question would be about which activities were driving that anyway, so it would have to measured at the activity level.

 

This could explode with complexity if the user had wide freedom on setting dates.  I think you would have to drive it from a repeating pattern of data dates.  But maybe not…  Maybe it would recalculate every time you ‘schedule’ (depending whether we drive ours by data date like P6, or auto-sched like MSProj).  It would be a process thing for the user to know to do the ‘schedule’ step and use that for reporting.  (although, now that I think about it, could you report on plan vs actual for any timeframe?  I guess you could…  you’d have to set the time period in question, ie) do we look at one week of data prior to the data date, or one month…)

 

Anyway; suffice to say, there are details that would have to be examined.  But even if it was a dataset that was overwritten each reporting cycle that could not be re-created, I think it would still have a lot of value.

 

I am doing some Google homework to see if I can arm-wrestle P6 into doing something for me, but at this point, I’m expecting that the prior week progress data will come from other contractor reporting, so we will be a bit disjointed.  But that will still be a much better meeting than we have been having!

 

### Cory wrote:


Hi Dan,

I have a number of things to comment on (above and beyond my response tonight), and you are correct in the "explode with complexity" part. Generalizing the concept of "last week's schedule" is the important part, the valuable part, and the hard part.

As for your P6 needs right now, baselines are your friend. To do what you require, you should take a baseline of the schedule every week, and just label it as such. Then, if you assign (temporarily) that baseline as the project baseline, you can get the following (which I will explain)


![image](https://user-images.githubusercontent.com/609799/56464046-d40abe80-639d-11e9-8283-27856f36d271.png)

(Please note, to roll up % complete requires cost information in the baseline, which is absent in this example, but you can easily figure it out from the hours described next.) The column 'Budget At Completion (BAC) - Labour Units' shows the Budgeted Hours for the activity in the baseline. 'Planned Value Labour Units' shows the expected earned hours in the baseline, based on the data date used to reschedule. 'Earned Value Labour Units' shows the EV, based in this example on 'Activity % Complete' X 'Budget At Completion (BAC) - Labour Units' (where Activity % Complete is driven by Physical % Complete based on how I set it up). 

The key point here is that after every update, you store a new baseline. Then, after the next update, you assign the previous baseline as the project baseline, and use the hours described in the previous paragraph to show what should have been earned to date (based on last week's schedule) vs what was actually earned. Excel needs to store the historical distribution of the EV, but the baselining every week helps keep track of the plan for next week.

if EV(lw) is stored in excel, then for each weekly update:
1) Set the project baseline equal to the baseline stored last week 
2) Earned Value over this week = Earned Value - Earned Value Last Week -----------(stored in excel, EV(lw) )
3) What we should have earned = Planned Value - Earned Value Last Week ---------- (Planned Value is from the baseline stored last week)
4) Store the periodic and cumulative earned value ---------------- (This is EV(lw), P6 does not store history very well in this regard) 
5) Take a new baseline
