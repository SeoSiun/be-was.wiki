# Stream

- 데이터가 출발지에서 도착지로, 단일방향으로 흘러가는 것
- 프로그램에서는 외부에서 데이터를 읽어오거나 외부로 데이터를 출력하는 작업이 빈번하게 일어남.
    
    이때 데이터가 이동하는 통로를 Strem이라 함.
    
- 프로세스가 데이터의 도착지라면 InputStream(입력 스트림), 프로세스가 데이터의 출발지라면 OutputStream(출력 스트림)이라 함.

# 바이트 기반 스트림

## InputStream

- 바이트 기반 입력 스트림의 최상위 추상 클래스
- 모든 바이트 기반 입력 스트림은 InputStream을 상속 받음
- 파일, 소켓, 키보드,.. 에서 입력한 데이터를 읽을 때 사용

### int read()

- InputStream에서 한 바이트를 읽어서 int 값으로 반환

### int read(byte[] b)

- 파라미터로 받은 바이트 배열에 InputStream으로부터 읽어들인 데이터를 저장
- 최대 b의 길이만큼의 바이트를 읽음.
- 읽은 바이트 수를 리턴

### int read(byte[]b, int off, int len)

- InputStream으로부터 읽어들인 데이터 `len`개를 파라미터로 받은 바이트 배열의 index `off`부터 `len` 개 저장
- 읽은 바이트 수를 리턴

## OutputStream

- 바이트 기반 출력 스트림의 최상위 추상 클래스
- 모든 바이트 기반 출력 스트림은 OutputStream을 상속 받음

### void write(int b)

- OutputStream으로 단일 바이트를 출력
- int형 (4byte)를 받지만 마지막 1byte만 출력됨

### void write(byte[] b)

- 파라미터로 받은 바이트 배열을 OutputStream으로 전송

### void write(byte[] b, int off, int len)

- 파라미터로 받은 바이트 배열의 index `off`부터 `len`개의 데이터를 OutputStream으로 전송