# Stats and their classes

Generally everything can be monitored with MoSKito. However, some things need to be monitored more often than others. And some things needs to be monitored so often, that they come out of the box. Here a list of Stats objects that come out of the box. Stat objects represents stats (statistics) about something that can be count. A single stat object represents usage of a single monitored object, that can be an url, a method, a business case, a thread, a memory pool, a disk or file, a cpu or anything else worth monitoring.

Below you will see general stat class and what is monitored. 

## Stats 
The following diagram gives a short overview of stat classes that come out of the box.
![stats](https://github.com/anotheria/moskito/assets/2864497/0c90efa5-f109-467a-ab34-1a71faa4815d)

### Before we begin

How to read the table:

Value | Meaning | Shortcuts | Unit | Notes
-- | -- | -- | -- | --
name of the value of the appropriate class | What does this attribute actually measure | What shortcuts can be used for generic access to this value | What is the unit (time, amount etc) | Something special to think about?

Please note, even the *Value* is the name of the StatValue Object used inside the Stats object*, the accessor methods can differ. For example, to add time to total time in totalRequests you have to call addExecutionTime. Also an accessor can do different type of things, for example:

```
public void addRequest() {
		totalRequests.increase();
		currentRequests.increase();
		maxCurrentRequests.setValueIfGreaterThanCurrentAsLong(currentRequests.getValueAsLong());
	}
	public void addExecutionTime(long time) {
		totalTime.increaseByLong(time);
		lastRequest.setValueAsLong(time);
		minTime.setValueIfLesserThanCurrentAsLong(time);
		maxTime.setValueIfGreaterThanCurrentAsLong(time);
	}
```
Please refer to the documentation and examples on how to use the stat objects correctly (or use built-in annotations) 






