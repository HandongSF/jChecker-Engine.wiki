jChecker는 JSON 형식의 정책파일을 입력받아 채점을 수행하고, JSON 형식의 결과 파일을 출력합니다.

채점은 컴파일/실행(테스트케이스), 클래스·메소드·상속 등 객체지향 요소(AST 기반) 규칙을 조합하여 구성할 수 있습니다.


[policy.json](https://github.com/user-attachments/files/21908915/policy.json)
 
[test.zip](https://github.com/user-attachments/files/21908917/test.zip)


### (1) Input File 

검사 항목 활성화 여부, 감점 규칙, 테스트 케이스, 피드백 설정 등 패점 정책 전반을 포함합니다.
```
{
  "token": "example-token",                // 채점 요청을 식별하기 위한 인증 토큰
  "itoken": "example-itoken",              // 내부 처리용 토큰(서버 연결용)
  "className": "Main",                     // main method가 포함된 클래스의 이름
  "instructor": "InstructorName",          // 과제 출제 담당 교수 또는 TA 이름
  "point": 10.0,                           // 과제 총점
  "feedback": true,                        // 피드백 제공 여부 (true면 상세 채점 결과 제공)
  "dueDate": "2025-08-31 23:59:59",        // 과제 마감 기한 (지각 여부 판단용)
  "feedbackLevel": 1,                      // 피드백 상세 레벨 (0: 결과만, 1: 항목별 결과, 2: 상세 메시지)
               
  "compiled": {                            // (1) Compiler 검사 설정  
    "state": true,                         // 컴파일 기능 검사 활성화 여부 (false인 경우, className 기반으로 직접 실행)
    "buildTool": false,                    // Gradle 등 빌드 툴 사용 여부 (false인 경우, main method가 포함된 클래스의 fully qualified name(패키지 포함)을 반드시 기입해야 함)
    "deductPoint": 0.0                     // 컴파일 실패 시 감점 점수
  },
  
  "oracle": {                              // (2) Oracle (Test case) 검사 설정 
    "state": true,                         // 테스트 케이스 기반 실행 검사 활성화 여부
    "input": [""],                         // 프로그램 실행 시 전달할 입력값 (입력이 없는 경우, 빈 문자열을 반드시 포함해야 함)
    "checksum": [""],                      // 출력 결과의 checksum 값 (출력이 없는 경우, 빈 문자열을 반드시 포함해야 함)
    "output": ["Hello World"],             // 예상 출력값
    "deductPoint": 10.0,                   // 테스트 케이스 실패 시 감점 점수
    "maxDeduct": 10.0,                     // 최대 감점 점수
    "filePath": ["Main.java"]              // 결과 확인에 사용할 파일 경로
  },
  
  "packages": { "state": false },          // (3) Package 구조 검사
  
  "classes": {                             // (4) Class 존재 여부 검사
    "state": true,                         // 필수 클래스 검사 활성화 여부
    "required": ["Main"],                  // 반드시 존재해야 하는 클래스 이름 목록
    "deductPoint": 0.0,                    // 클래스 누락 시 감점 점수
    "maxDeduct": 0.0                       // 최대 감점 점수
  },
  
  "methods": { "state": false },           // (5) 필수 메소드 사용 여부 검사
  "customException": { "state": false },   // (6) 사용자 정의 예외 클래스 구현 여부 검사
  "customStructure": { "state": false },   // (7) 사용자 정의 자료구조 클래스 구현 여부 검사
  "inheritSuper": { "state": false },      // (8) 필수 superclass 상속 여부 검사
  "inheritInterface": { "state": false },  // (9) 필수 interpace 구현 여부 검사
  "overriding": { "state": false },        // (10) 메소드 overriding 여부 검사
  "overloading": { "state": false },       // (11) 메소드 overloading 검사 여부
  "thread": { "state": false },            // (12) 스레드 클래스 상속 및 사용 여부 검사
  "javadoc": { "state": false },           // (13) javadoc 주석 작성 여부 검사
  "encapsulation": { "state": false },     // (14) 캡슐화 원칙 준수 여부 검사
  "count": { "state": false }              // (15) method, field, 반복문 개수 검사
}
```


### (2) Output File

각 검사 항목별 위반 여부, 감점 내역, 최종 점수 등의 채점 결과를 포함합니다.
```
{
  "token": "example-token",         // 채점 요청을 식별하기 위한 인증 토큰 (입력과 동일)
  "isDirect": true,                 // 직접 실행 여부
  "className": "Main",              // main method가 포함된 클래스 이름
  "instructor": "InstructorName",   // 과제 출제 담당 교수 또는 TA 이름
  "point": 10.0,                    // 과제 총점
  
  "compile": {                      // (1) Compiler 검사 설정  
    "violation": true,              // 컴파일 관련 위반 사항 발생 여부
    "deductedPoint": 0.0            // 컴파일 실패 시 감점 점수
    
  },
  
  "oracle": {                       // (2) Oracle (Test case) 검사 설정 
    "violation": true,              // 테스트 케이스 위반 여부
    "checksum": true,               // checksum 일치 여부
    "violationNumber": ["1"],       // 실패한 테스트 케이스 번호 목록
    "inputViolationCount": 1,       // 입력값 관련 위반 개수
    "checksumNumber": ["1"],        // checksum이 일치한 테스트 번호
    "checksumViolationCount": 1,    // checksum 위반 개수
    "deductedPoint": 10.0           // 테스트 케이스로 인한 감점 점수
  },
  
  "classes": {                      // (3) Class 검사 결과
    "violation": true,              // 필수 클래스 위반 여부
    "violationCount": 1,            // 위반된 클래스 개수
    "deductedPoint": 0.0            // 클래스 검사로 인한 감점 점수
  },
  
  "delay": {                        // (4) 지각 여부 검사 결과
    "violation": false,             // 마감 기한 초과 여부
    "deductedPoint": 0              // 지각으로 인한 감점 점수
  },
  "result": 0                       // (5) 최종 점수
}
```


### (3) Command Line Usage

아래 명령어를 통해 jChecker를 실행하고, 결과를 출력합니다.
```
./lib -i ./test.zip -j ./policy.json -o .
```
-i : 채점 대상 학생 코드 ZIP 파일 경로

-j : 채점 정책 json 파일 경로

-o : 결과 파일 저장하는 경로


