## Event Capturing
Kotlin
```kotlin
// Action as a String
HotmobDataCollection.captureEvent(context, "EVENT", "ACTION")

// Action as a Map
val dataMap = HashMap<String, Object>()
dataMap.put("param1", "ABC")
dataMap.put("param2", "EFG")
dataMap.put("param3", "123")
HotmobDataCollection.captureEvent(context, "EVENT", dataMap)

// Action as a Map with Objects
val param1 = HashMap<String, Object>()
param1.put("subParam1", "ABC")
val param2 = HashMap<String, Object>()
param1.put("subParam1", "123")
param1.put("subParam2", "EFG")
val dataMap = HashMap<String, Object>()
dataMap.put("param1", param1)
dataMap.put("param2", param2)
HotmobDataCollection.captureEvent(context, "EVENT", dataMap)
```
Java
```java
// Action as a String
HotmobDataCollection.captureEvent(context, "EVENT", "ACTION");

// Action as a Map
HashMap<String, Object> dataMap = new HashMap<>();
dataMap.put("param1", "ABC");
dataMap.put("param2", "EFG");
dataMap.put("param3", "123");
HotmobDataCollection.captureEvent(context, "EVENT", dataMap);

// Action as a Map with Objects
HashMap<String, Object> param1 = new HashMap<>();
param1.put("subParam1", "ABC");
HashMap<String, Object> param2 = new HashMap<>();
param1.put("subParam1", "123");
param1.put("subParam2", "EFG");
HashMap<String, Object> dataMap = new HashMap<>();
dataMap.put("param1", param1);
dataMap.put("param2", param2);
HotmobDataCollection.captureEvent(context, "EVENT", dataMap);
```