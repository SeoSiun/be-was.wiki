# JVM?

- 자바를 실행하기 위한 가상 기계(컴퓨터)
- a **virtual machine** or a software implementation that enables a computer to run Java program
    - 컴퓨터가 자바 프로그램을 어디서나 실행할 수 있게 해줌
- Write Once, Run Anyware
    - 자바의 모토, JVM에서 돌아가니까 machine dependency가 없음

  ⇒ Java는 OS에 종속적이지 않다는 특징을 가짐.

- 또한 Java bytecode로 컴파일 될 수 있는 다른 언어도 실행할 수 있음 (Kotlin, Scala, ..)

# 컴파일-!

- Java 소스코드, `*.java`는 CPU가 인식하지 못하므로 기계어로 번역해줘야 한다.
    
    하지만 Java는 JVM을 거쳐서 실행되므로 바로 기계어로 컴파일되는 것이 아니라 
    
    JVM이 인식할 수 있는 java bytecode로 변환된다.
    
- `javac hello.java`
    - hello.java 파일을 hello.class(bytecode)로 컴파일해준다.
    
- bytecode는 기계어가 아니므로 OS에서 바로 실행할 수는 없고
    
    JVM이 bytecode를 OS가 이해할 수 있는 기계어로 번역해서 실행해줌.
    
    ⇒ bytecode는 OS 상관없이 JVM 위에서 동작할 수 있음
    

# JVM Architecture

- 아래 그림과 같이 JVM은 크게 세 개의 subsystem으로 나뉜다.

![jvm_architecture](https://www.javainterviewpoint.com/java-virtual-machine-architecture-in-java/jvm-architecture/)

## 1. Class Loader Subsystem

- JVM 내로 클래스 파일(*.class)을 로드
- 어떤 클래스가 처음으로 참조될 때(필요할 때) 해당 클래스를 로드한다. (동적으로 클래스 로딩)
    - lazy loading, dynamic loading

### 1-1. Loading : 클래스 정보(FQCN)를 메모리에 로딩

- Bootstrap class loader: bootstrap classpath에서 `rt.jar`에 담긴 클래스 파일만을 로딩
    - rt.jar에서 rt는 runtime을 의미. 즉, 자바 프로그램이 실행하는데 필요한 클래스 파일들을 묶어놓은 것으로 java.lang, java.util, java.io, … 등 Java 프로그래밍에서 자주 사용되는 기본적인 클래스, 인터페이스를 포함하고 있음.
- Extension Class Loader: ext 폴더 내에 있는 클래스들을 로딩
    - ext는 extention을 의미. 즉, 자바 확장 라이브러리가 위치하며, javax.* 들이 로딩됨
- Application class loader: 환경변수로 지정된 Application level classpath에 존재하는 클래스 로딩

- cf) FQCN (Full Qualified Class Name)
    - 클래스가 속한 패키지명을 모두 포함한 이름
    - ex) `String`의 FQCN은 `java.lang.String`
        - 이때 `String`은 Alias name

### 1-2. Linking: 클래스 파일 검사, 정적 변수 기본값으로 저장

- verify: 바이트코드가 올바른지 검사, 비정상적이면 오류 발생
- prepare: 모든 정적 변수(static variable)에 대해 메모리가 할당 후 defalt값으로 초기화해줌.
- resolve: 심볼릭 메모리 참조(FQCN)를 실제 메모리 영역에 대한 참조(실제 메모리 주소)로 변환

### 1-3. initialization: 정적 변수 초기값으로 저장 후 static block 실행

## 2. Runtime Data Area

### 2-1. Method Area

- JVM마다 오직 하나의 메소드 영역만 존재 (모든 쓰레드가 공유)
- 클래스 정보 저장
    - FQCN, 메서드, 정적 변수, 상수 등을 저장.
- Constant Pool
    - 메소드 영역 내에 있는 특별한 공간으로, 리터럴 상수 등 클래스 파일에 있는 상수를 저장

### 2-2. Heap Area

- JVM마다 오직 하나의 Heap 영역만 존재 (모든 쓰레드가 공유)
- 모든 객체(new로 만든 애들)와 객체의 인스턴스 변수, array가 저장됨

### 2-3. Stack Area

- Thread마다 하나의 stack 영역이 존재한다. (각 쓰레드 사이에 공유되지 않음)
- method call을 하면 스택 메모리 내에 Stack Frame이 만들어지고, 해당 공간에 모든 local 변수가 저장된다.

### 2-4. PC Registers

- Thread마다 하나의 PC register가 존재한다. (각 쓰레드 사이에 공유되지 않음)
- 다음 실행할 instruction의 주소 (context switch 하려면 쓰레드마다 저장해야한다)

### 2-5. Native Method stacks

- C, C++로 작성된 메소드로, JNI를 이용해서 쓸 수 있다.

## 3. Execution Engine

- Class Loader가 Runtime Data Area에 할당한 bytecode가 Execution Engine에 의해 기계가 실행할 수 있는 형태로 변경되어 실행됨

### 3-1. Interpreter

- 인터프리터는 bytecode를 빠르게 번역하지만, 느리게 실행된다.
    - Execution engine은 자바 바이트 코드를 명령어 단위로 읽어서 실행함.
        
        한 줄씩 수행하기 때문에 느리다는 단점이 있음!
        
        cf) 컴파일러는 소스코드 전체를 기계어로 변환하고 한 번에 실행하므로 속도가 빠름
        
- 또한 한 메소드가 여러 번 호출되면, 호출될 때마다 새로 번역해줘야한다는 단점이 있음.

### 3-2. JIT(Just-In-Time) Compiler

- Execution Engine은 인터프리터를 사용해 bytecode를 번역하는데, 이때 반복되는 코드를 발견하면 JIT compiler를 사용하여, bytecode 전체를 native code로 변환해준다.
    
    이후 같은 메소드가 호출되면 native code를 바로 사용하여 성능을 향상시킴(인터프리터의 단점 보완)
    
- Intermediate Code Generator: intermediate code 생성-!
- Code Optimizer: 위에서 생성된 intermediate code를 최적화
- Target Code Generator: Machine code / Native code를 생성
- Profiler: 반복되는 메소드(native code로 변환할 부분)를 찾아내요!

### 3-3. Garbage Collection

- 참조를 잃은 객체(더이상 사용되지 않는 인스턴스)들을 찾아서 메모리에서 제거해준다!

### 

# cf) JVM은 Stack machine이다?

## 레지스터 기반 VM vs. 스택 기반 VM

→ 피연산자를 저장하고 다시 가져오는 매커니즘의 차이!

### 스택기반 VM → JVM!

- 대다수의 가상머신이 스택기반
- 피연산자와의 연산후 결과를 스택에 저장
- 피연산자의 메모리 위치를 기억할 필요 없음 (Stack에서 pop하면 됨)
- 스택 pop & push 연산이 추가로 필요함

### 레지스터 기반 VM

- 피연산자가 CPU 레지스터에 저장됨
- 피연자의 위치(레지스터 주소)를 기억해야함
- push & pop 연산이 필요없음 (필요한 연산 수를 줄일 수 있음)
- 하지만 스택기반보다 명령어의 길이가 길다. (레지스터 주소를 명시해야하므로)