Welcome to the jChecker-Engine wiki!


[policy.json](https://github.com/user-attachments/files/21908915/policy.json) 


[test.zip](https://github.com/user-attachments/files/21908917/test.zip)

These files should be used for test.

```
./lib -i .\test.zip -j .\policy.json -o . 
``` 

Expected output:
```Compile state : 127
There is a log file!!
****************************************
RESULT: {
  "token": "example-token",
  "isDirect": true,
  "className": "Main",
  "instructor": "InstructorName",
  "point": 10.0,
  "compile": {
    "violation": true,
    "deductedPoint": 0.0
  },
  "oracle": {
    "violation": true,
    "checksum": true,
    "violationNumber": [
      "1"
    ],
    "inputViolationCount": 1,
    "checksumNumber": [
      "1"
    ],
    "checksumViolationCount": 1,
    "deductedPoint": 10.0
  },
  "classes": {
    "violation": true,
    "violationCount": 1,
    "deductedPoint": 0.0
  },
  "delay": {
    "violation": false,
    "deductedPoint": 0
  },
  "result": 0
}
```


