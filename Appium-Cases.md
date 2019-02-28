## Appium Cases Support 

### Android cases

#### start app

> using the appium normal desired_caps to start an app

```json
       "desired_caps": {
                "automationName": "UiAutomator2",
		"platformName": "Android",
		"platformVersion": "9",
		"deviceName": "Android",
		"appPackage": "com.xxxx.xxxxx",
		"appActivity": ".XxxActivity",
		"noReset": true
	}
```

#### test stages

```java
    {
	"id": 1,                                    \\ stage id
	"name": "先退下",                            \\ stage name
	"operation": "click",                       \\ stage action , support click, swipe, send_keys
	"path": {                                  
		"xpath": "//*[@text='先退下']"       \\ to locate the element, support xpath, id, name, ...
	},
	"try": true,                                 \\ try, if true: stage can failed, if false: fast failed case
	"info": null,                                \\ info: if `action` is `send_keys", {"keys": "here is the infos"}
	"sleep": 1                                   \\ after action, sleep time
    }
```

### full config 

```json
{
	"testcases": [
		{
		"id": 5,
		"name": "test read 13",
		"subid": 1,
		"subname": "default",
		"app_name": "default",
		"run": true,
		"type": "app",
	        "wait_time": 5,
		"appWaitActivity": "com.xxx.xxxxx",
		"desired_caps": {
			"automationName": "UiAutomator2",
			"platformName": "Android",
			"platformVersion": "9",
			"deviceName": "Android",
			"appPackage": "com.xxx.xxxxxx",
			"appActivity": ".XXXActivity",
			"noReset": true
		},
		"stage": [
			{
				"id": 1,
				"name": "先退下",
				"operation": "click",
				"path": {
					"xpath": "//*[@text='先退下']"
				},
				"try": true,
				"info": null,
				"sleep": 1
			},
			{
				"id": 2,
				"name": "点击弹窗",
				"operation": "click",
				"path": {
					"id": "com.xxxx.xxxxx/close"
				},
				"try": false,
				"info": null,
				"sleep": 1
			}
		],
		"dependent": null
	}
	],
	"dbconfig": [{
		"id": 1,
		"sql_name": "mysql1",
		"protocol": "mysql",
		"host": "192.168.1.108",
		"port": 3306,
		"username": "root",
		"password": "root",
		"database": "visual"
	}],
	"config": [{
		"name": "test appium test",
		"benchname": "test appium android",
		"protocol": "http",
		"host_port": "test.baidu.com"
	}]
}
```


