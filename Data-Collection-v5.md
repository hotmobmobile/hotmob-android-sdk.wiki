## Event Capturing
```java
// Action as a String
DataCollection.captureEvent(context, "EVENT", "ACTION");

// Action as a Map
HashMap<String, Object> dataMap = new HashMap<>();
dataMap.put("param1", "ABC");
dataMap.put("param2", "EFG");
dataMap.put("param3", "123");
DataCollection.captureEvent(context, "EVENT", dataMap);

// Action as a Map with Objects
HashMap<String, Object> param1 = new HashMap<>();
param1.put("subParam1", "ABC");
HashMap<String, Object> param2 = new HashMap<>();
param1.put("subParam1", "123");
param1.put("subParam2", "EFG");
HashMap<String, Object> dataMap = new HashMap<>();
dataMap.put("param1", param1);
dataMap.put("param2", param2);
DataCollection.captureEvent(context, "EVENT", dataMap);

// Timed Event, the time will be the time gap between DataSet init and DataCollection.captureEvent() call
DataSet timedEvent = new DataSet();
timedEvent.add("key1", "value1");
DataCollection.captureEvent(getContext(), "EVENT", timedEvent);
```