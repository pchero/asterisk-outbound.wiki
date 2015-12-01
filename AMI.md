# AMI Action
## OutCampaignCreate
#### Description
Create new campaign.

#### Parameters
Name 
Detail
Plan
Dlma
Queue

#### Response


## OutCampaignDelete
Uuid

## OutCampaignUpdate

# AMI Event
## OutCampaignUpdate
#### Description
Notify event message for campaign info update.
<pre>
Event: OutCampaignUpdate
Privilege: message,all
Uuid: 8cd1d05b-ad45-434f-9fde-4de801dee1c7
Name: sample_campaign
Detail: <unknown>
Status: 0
Plan: 5ad6c7d8-535c-4cd3-b3e5-83ab420dcb56
Dlma: e276d8be-a558-4546-948a-f99913a7fea2
Queue: 1c8eeabb-1dbc-4b75-a688-dd5b79b5afc6
</pre>

## OutPlanCreate
<pre>
Action: OutPlanCreate

Response: Success
Message: Plan created successfully

Event: OutPlanCreate
Privilege: message,all
Uuid: 9b3e7cd0-0c3d-4b8d-ae8d-9dc787e4415e
Name: <unknown>
Detail: <unknown>
DialMode: 0
DialTimeout: 30000
CallerId: <unknown>
AnswerHandle: 1
DlEndHandle: 1
RetryDelay: 50000
TrunkName: <unknown>
MaxRetryCnt1: 5
MaxRetryCnt2: 5
MaxRetryCnt3: 5
MaxRetryCnt4: 5
MaxRetryCnt5: 5
MaxRetryCnt6: 5
MaxRetryCnt7: 5
MaxRetryCnt8: 5
</pre>

## OutPlanShow
<pre>
Action: OutPlanShow
Uuid: 9b3e7cd0-0c3d-4b8d-ae8d-9dc787e4415e

Response: Success
EventList: start
Message: Plan List will follow

Event: OutPlanEntry
Uuid: 9b3e7cd0-0c3d-4b8d-ae8d-9dc787e4415e
Name: <unknown>
Detail: <unknown>
DialMode: 0
DialTimeout: 30000
CallerId: <unknown>
AnswerHandle: 1
DlEndHandle: 1
RetryDelay: 50000
TrunkName: <unknown>
MaxRetryCnt1: 5
MaxRetryCnt2: 5
MaxRetryCnt3: 5
MaxRetryCnt4: 5
MaxRetryCnt5: 5
MaxRetryCnt6: 5
MaxRetryCnt7: 5
MaxRetryCnt8: 5

Event: OutPlanListComplete
EventList: Complete
ListItems: 1
</pre>

<pre>
Action: OutPlanShow

Response: Success
EventList: start
Message: Plan List will follow

Event: OutPlanEntry
Uuid: 5ad6c7d8-535c-4cd3-b3e5-83ab420dcb56
Name: sample_plan
Detail: <unknown>
DialMode: 1
DialTimeout: 30000
CallerId: <unknown>
AnswerHandle: 1
DlEndHandle: 1
RetryDelay: 50000
TrunkName: trunk_test_1
MaxRetryCnt1: 5
MaxRetryCnt2: 5
MaxRetryCnt3: 5
MaxRetryCnt4: 5
MaxRetryCnt5: 5
MaxRetryCnt6: 5
MaxRetryCnt7: 5
MaxRetryCnt8: 5

Event: OutPlanEntry
Uuid: 9b3e7cd0-0c3d-4b8d-ae8d-9dc787e4415e
Name: <unknown>
Detail: <unknown>
DialMode: 0
DialTimeout: 30000
CallerId: <unknown>
AnswerHandle: 1
DlEndHandle: 1
RetryDelay: 50000
TrunkName: <unknown>
MaxRetryCnt1: 5
MaxRetryCnt2: 5
MaxRetryCnt3: 5
MaxRetryCnt4: 5
MaxRetryCnt5: 5
MaxRetryCnt6: 5
MaxRetryCnt7: 5
MaxRetryCnt8: 5

Event: OutPlanEntry
Uuid: dba66172-4f53-4a95-aaf4-94286d814745
Name: <unknown>
Detail: <unknown>
DialMode: 0
DialTimeout: 30000
CallerId: <unknown>
AnswerHandle: 1
DlEndHandle: 1
RetryDelay: 50000
TrunkName: <unknown>
MaxRetryCnt1: 5
MaxRetryCnt2: 5
MaxRetryCnt3: 5
MaxRetryCnt4: 5
MaxRetryCnt5: 5
MaxRetryCnt6: 5
MaxRetryCnt7: 5
MaxRetryCnt8: 5

Event: OutPlanListComplete
EventList: Complete
ListItems: 3
</pre>