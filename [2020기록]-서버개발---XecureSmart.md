# 환경
>tomcat9, springFramework, linux(3.10.0-1062.4.1.el7.x86_64)

# 참고사항
> 전자서명 유효성 검증은 anysignMobile에 적용한 서버로직과 공유해서 사용할 수 있다.<br>
> 어차피, 공인인증서 전자서명 과정이 anysign이냐 xecureSmart이냐 차이일 뿐.<br>
> 둘의 결과물(signedMsg, VidMsg)은 동일하기 때문이다.<br>

# 문제내용

## 서버인증서를 못가져오는 문제
> 서버기동시 에러내용도 같이 첨부한다.<br>
> 하지만, 담당자분 의견으로는 서버키를 잘 가져오는 이전상황에도 같은 Exception에러가 발생했다고 했다.<br>
> 아래 내용은 참고용으로만 작성한다.<br>

```xml
java.lang.UnsatisfiedLinkError: no XNESService in java.library.path
        at java.lang.ClassLoader.loadLibrary(ClassLoader.java:1860)
        at java.lang.Runtime.loadLibrary0(Runtime.java:870)
        at java.lang.System.loadLibrary(System.java:1124)
        at com.hsecure.XecureAnySign.server.service.jniload.XNESJNILoad.<clinit>(XNESJNILoad.java:14)
        at com.hsecure.XecureAnySign.server.service.servlet.XNESServletContextListner.contextInitialized(XNESServletContextListner.java:97)
        at org.apache.catalina.core.StandardContext.listenerStart(StandardContext.java:4678)
        at org.apache.catalina.core.StandardContext.startInternal(StandardContext.java:5139)
        at org.apache.catalina.util.LifecycleBase.start(LifecycleBase.java:183)
        at org.apache.catalina.core.StandardContext.reload(StandardContext.java:3754)
        at org.apache.catalina.loader.WebappLoader.backgroundProcess(WebappLoader.java:299)
        at org.apache.catalina.core.StandardContext.backgroundProcess(StandardContext.java:5527)
        at org.apache.catalina.core.ContainerBase$ContainerBackgroundProcessor.processChildren(ContainerBase.java:1353)
        at org.apache.catalina.core.ContainerBase$ContainerBackgroundProcessor.processChildren(ContainerBase.java:1357)
        at org.apache.catalina.core.ContainerBase$ContainerBackgroundProcessor.processChildren(ContainerBase.java:1357)
        at org.apache.catalina.core.ContainerBase$ContainerBackgroundProcessor.run(ContainerBase.java:1335)
        at java.util.concurrent.Executors$RunnableAdapter.call(Executors.java:511)
        at java.util.concurrent.FutureTask.runAndReset(FutureTask.java:308)
        at java.util.concurrent.ScheduledThreadPoolExecutor$ScheduledFutureTask.access$301(ScheduledThreadPoolExecutor.java:180)
        at java.util.concurrent.ScheduledThreadPoolExecutor$ScheduledFutureTask.run(ScheduledThreadPoolExecutor.java:294)
        at java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1149)
        at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:624)
        at org.apache.tomcat.util.threads.TaskThread$WrappingRunnable.run(TaskThread.java:61)
        at java.lang.Thread.run(Thread.java:748)

09:25:42.432 [Catalina-utility-2] ERROR [c.h.X.s.s.e.XNESServiceException] <init> - [ ErrorCode : 531102 ][ ErrorMessage : JNI Symbol Not Found ]
09:25:42.432 [Catalina-utility-2] ERROR [c.h.X.s.s.e.XNESServiceException] <init> -
java.lang.UnsatisfiedLinkError: com.hsecure.XecureAnySign.server.service.core.XNESServerUtility.getPrivateKeyNative([BLjava/lang/String;)Ljava/lang/String;
        at com.hsecure.XecureAnySign.server.service.core.XNESServerUtility.getPrivateKeyNative(Native Method)
        at com.hsecure.XecureAnySign.server.service.common.XNESConfigManager.loadCertificateAndKey(XNESConfigManager.java:192)
        at com.hsecure.XecureAnySign.server.service.servlet.XNESServletContextListner.contextInitialized(XNESServletContextListner.java:121)
        at org.apache.catalina.core.StandardContext.listenerStart(StandardContext.java:4678)
        at org.apache.catalina.core.StandardContext.startInternal(StandardContext.java:5139)
        at org.apache.catalina.util.LifecycleBase.start(LifecycleBase.java:183)
        at org.apache.catalina.core.StandardContext.reload(StandardContext.java:3754)
        at org.apache.catalina.loader.WebappLoader.backgroundProcess(WebappLoader.java:299)
        at org.apache.catalina.core.StandardContext.backgroundProcess(StandardContext.java:5527)
        at org.apache.catalina.core.ContainerBase$ContainerBackgroundProcessor.processChildren(ContainerBase.java:1353)
        at org.apache.catalina.core.ContainerBase$ContainerBackgroundProcessor.processChildren(ContainerBase.java:1357)
        at org.apache.catalina.core.ContainerBase$ContainerBackgroundProcessor.processChildren(ContainerBase.java:1357)
        at org.apache.catalina.core.ContainerBase$ContainerBackgroundProcessor.run(ContainerBase.java:1335)
        at java.util.concurrent.Executors$RunnableAdapter.call(Executors.java:511)
        at java.util.concurrent.FutureTask.runAndReset(FutureTask.java:308)
        at java.util.concurrent.ScheduledThreadPoolExecutor$ScheduledFutureTask.access$301(ScheduledThreadPoolExecutor.java:180)
        at java.util.concurrent.ScheduledThreadPoolExecutor$ScheduledFutureTask.run(ScheduledThreadPoolExecutor.java:294)
        at java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1149)
        at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:624)
        at org.apache.tomcat.util.threads.TaskThread$WrappingRunnable.run(TaskThread.java:61)
        at java.lang.Thread.run(Thread.java:748)

09:25:42.438 [Catalina-utility-2] INFO  [c.h.X.s.d.i.XNESRepositoryManager] <init> - ---------- DB Schema Use false

```

그런데, 시간이 지나 오전 10시가 되자.

```xml

// 안되던것.
09:14:15.709 [ajp-nio-10.10.20.178-8009-exec-1] DEBUG [com.abllife.map.com.cert.CertService] getServerCert - ## XecureConfig 내용 조회 완료.
09:14:15.709 [ajp-nio-10.10.20.178-8009-exec-1] DEBUG [com.abllife.map.com.cert.CertService] getServerCert - getServerCert 인증서 가져오기 프로세스 new VidVerifier(xecureConfig)
09:14:15.709 [ajp-nio-10.10.20.178-8009-exec-1] DEBUG [com.abllife.map.com.cert.CertService] getServerCert - getServerCert 인증서 가져오기 finally :
09:14:15.710 [ajp-nio-10.10.20.178-8009-exec-1] INFO  [c.a.m.o.c.i.AuthCheckInterceptor] afterCompletion - afterCompletion
09:14:19.489 [ajp-nio-10.10.20.178-8009-exec-2] WARN  [com.abllife.map.com.eai.EaiService] getEaiLocalTrans - eaiLocalTrans은 [N]
09:14:19.489 [ajp-nio-10.10.20.178-8009-exec-2] INFO  [com.abllife.map.com.eai.EaiService] getLogicalQueueName - 지정한 정보가 없어 설정값을 사용을 시도합니다.

// 되는로그
10:19:10.022 [ajp-nio-10.10.20.178-8009-exec-9] DEBUG [com.abllife.map.com.cert.CertService] getServerCert - ## XecureConfig 내용 조회 완료.
10:19:10.022 [ajp-nio-10.10.20.178-8009-exec-9] DEBUG [com.abllife.map.com.cert.CertService] getServerCert - getServerCert 인증서 가져오기 프로세스 new VidVerifier(xecureConfig)
10:19:10.030 [ajp-nio-10.10.20.178-8009-exec-9] DEBUG [com.abllife.map.com.cert.CertService] getServerCert - getServerCert 인증서 가져오기 프로세스 시작 vidVerifier.ServerCert()
10:19:10.030 [ajp-nio-10.10.20.178-8009-exec-9] DEBUG [com.abllife.map.com.cert.CertService] getServerCert - getServerCert 인증서 가져오기 프로세스 완료.
10:19:10.030 [ajp-nio-10.10.20.178-8009-exec-9] DEBUG [com.abllife.map.com.cert.CertService] getServerCert - cert get : -----BEGIN CERTIFICATE-----
MIIDqzCCApOgAwIBAgICDU4wDQYJKoZIhvcNAQEFBQAwgZIxCzAJBgNVBAYTAktS
MR4wHAYDVQQKExVTb2Z0Zm9ydW0gQ29ycG9yYXRpb24xHjAcBgNVBAsTFVNlY3Vy
aXR5IFJORCBEaXZpc2lvbjEcMBoGA1UEAxMTU29mdGZvcnVtIFB1YmxpYyBDQTEl
MCMGCSqGSIb3DQEJARYWY2FtYXN0ZXJAc29mdGZvcnVtLmNvbTAeFw0xNzA1MTcw
NjA3MzJaFw0yMjA1MTYwNjA3MzJaMFgxCzAJBgNVBAYTAktSMQ0wCwYDVQQKDAR0
ZXN0MQ0wCwYDVQQLDAR0ZXN0MQ0wCwYDVQQDDAR0ZXN0MRwwGgYJKoZIhvcNAQkB
Fg10ZXN0QHRlc3QuY29tMIGeMA0GCSqGSIb3DQEBAQUAA4GMADCBiAKBgF7b+1hk
S/PJzDAsLDBQp4n80xMknloopckKtz+43y4cmLLS9aqFS4Eir3F8hkKvrShCN2LH
7eTQCX0r2mid8IaweJ6azOxeZ06KVEKOxquBGYRn4Y10bT2UU0PtxjqtZv0Ay2++
uybyI6Ggf2bpIeVtUjiWorZgkcHZfhiOLWUtAgMBAAGjgcgwgcUwHwYDVR0jBBgw
FoAULkmrJ4royK+XdTfei3S7JA4NJ18wHQYDVR0OBBYEFOH6c0HaTtXAih8BCl6M
0YO3xnPiMAsGA1UdDwQEAwIEsDAMBgNVHRMBAf8EAjAAMGgGA1UdHwRhMF8wXaBb
oFmGV2xkYXA6Ly9sZGFwLnNvZnRmb3J1bS5jby5rcjozODkvY249c2Usbz1zb2Z0
Zm9ydW0sYz1rcj9jZXJ0aWZpY2F0ZVJldm9jYXRpb25saXN0O2JpbmFyeTANBgkq
hkiG9w0BAQUFAAOCAQEAEjbWxgm3/1Im34vrMXiZOQd0McKbyPn+0KcRjYz+dEUK
LV+sf8xt3e0Enre24HYLXVLATrjlgb7ilhcNimkHAS+ct5gRjnmcCEt3ENA/TIdS
exkXU92i9HM78YfAi1vPcwALk5f7LGquU0Q5kufSdtyvEm3ChP6JX8eOzbh9DhNu
KOSmotFOGA7GRR7HuyVro19phEEYyvi2zERZy0VFsyJK12zajB7yeoHuwnSfJs9v
okydmZNmAWiXy3edMip/H+xI0p3DqcUUqqGq/aW0cw8HDjPTtF+2aBgCviAC/RhS
Cy37oyBLmWd0F7U53C94D1ejvu/Co+uAhEUjCD44pw==
-----END CERTIFICATE-----


// 딱히 서버 재기동도 하지 않았어서,
// 인프라 문제로 확인된다. 이 기간에 데이터센터 이전작업도 있고해서... 그렇다구.
```


## 추가중...