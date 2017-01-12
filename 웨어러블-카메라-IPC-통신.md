### 다른 Process 간 웨어러블로 부터 전달받은 영상 데이터를 통신하는 시퀸스 다이어그램

# 설명 
 - https://github.com/saki4510t/UVCCamera Open Source 를 활용하여 작성
 - Open -> Start Preview -> Stop Preview -> Close의 Cycle을 설명함.
 - 다른 Process 간 통신하기 위해선 Shared Memory 를 활용해야함. 
 - Shared Memory 의 ParcelFileDescriptor를 통하여 Read 할 수 있음.
![](https://github.com/kimtaesu/photofolio/blob/master/screenshot/IPCStream.jpg)
