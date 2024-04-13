# EXAMPLE OF TEST SCENARIO
See below : 
`"key": "\"EMP-123\"",`

```JSON
{
    "scenarioName": "DEMO SCENARIO",
    "steps": [
        {
            "name": "do_produce",
            "url": "kafka-topic:THE_TOPIC2",
            "operation": "produce",
            "request": {
                "recordType": "JSON",
                "records": [
                    {
                        "key": "\"EMP-123\"",
                        "value": {
                            "appName": "App X"
                        }
                    }
                ]
            },
            "verify": {
                "status": "Ok"
            }
        },
        {
            "name": "do_consume",
            "url": "kafka-topic:THE_TOPIC2",
            "operation": "consume",
            "request": {
                "consumerLocalConfigs": {
                    "recordType": "JSON",
                    "commitSync": true,
                    "showRecordsConsumed": true,
                    "maxNoOfRetryPollsOrTimeouts": 3
                }
            },
            "verify": {
                "size": 1,
                "records": [
                    {
//                        "key": "${$.do_produce.request.records[0].key}", //<----- DO NOT ASSERT THE KEY(See below on how to assert the key.)
                        "value": {
                            "appName": "App X"
                        }
                    }
                ]
            }
        }
    ]
}
```

# OUTPUT
```JAVA
2024-04-13 11:07:34,856 [main] WARN  o.j.z.c.r.ZeroCodeMultiStepsScenarioRunnerImpl - 
-----------------------------------------------------------------------------------

Scenario:
+++++++++

DEMO SCENARIO 

-----------------------------------------------------------------------------------

***Step PASSED - Scenario:DEMO SCENARIO -> do_produce
--------- TEST-STEP-CORRELATION-ID: 4e2cb1fb-a4d9-448a-b2fc-58820e56028a ---------
*requestTimeStamp:2024-04-13T11:07:34.882
step:do_produce
id:None
url:kafka-topic:THE_TOPIC2
method:PRODUCE
request:
{
  "recordType" : "JSON",
  "records" : [ {
    "key" : "\"EMP-123\"",
    "value" : {
      "appName" : "App X"
    }
  } ]
} 
--------- TEST-STEP-CORRELATION-ID: 4e2cb1fb-a4d9-448a-b2fc-58820e56028a ---------
Response:
{
  "status" : "Ok",
  "recordMetadata" : {
    "offset" : 0,
    "timestamp" : 1713002855330,
    "serializedKeySize" : 9,
    "serializedValueSize" : 19,
    "topicPartition" : {
      "hash" : 273628274,
      "partition" : 0,
      "topic" : "THE_TOPIC2"
    }
  }
}
*responseTimeStamp:2024-04-13T11:07:35.364 
*Response delay:482.0 milli-secs 
---------> Expected Response: <----------
{
  "status" : "Ok"
} 
 
-done-


***Step PASSED - Scenario:DEMO SCENARIO -> do_consume
--------- TEST-STEP-CORRELATION-ID: d503b36d-0cc8-4cf0-9497-57a3d7540315 ---------
*requestTimeStamp:2024-04-13T11:07:35.367
step:do_consume
id:None
url:kafka-topic:THE_TOPIC2
method:CONSUME
request:
{
  "consumerLocalConfigs" : {
    "recordType" : "JSON",
    "commitSync" : true,
    "showRecordsConsumed" : true,
    "maxNoOfRetryPollsOrTimeouts" : 3
  }
} 
--------- TEST-STEP-CORRELATION-ID: d503b36d-0cc8-4cf0-9497-57a3d7540315 ---------
Response:
{
  "records" : [ {
    "key" : "EMP-123",
    "value" : {
      "appName" : "App X"
    },
    "headers" : { }
  } ],
  "size" : 1
}
*responseTimeStamp:2024-04-13T11:07:47.724 
*Response delay:12357.0 milli-secs 
---------> Expected Response: <----------
{
  "size" : 1,
  "records" : [ {
    "value" : {
      "appName" : "App X"
    }
  } ]
} 
 
-done-

```