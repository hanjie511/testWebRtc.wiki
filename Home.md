# 基于Goolge开源的WebRTC框架实现Android端与Android端、Android端与浏览器端、浏览器与浏览器端的音视频通话的功能
## 什么是WebRTC  
  WebRTC(Web Real-Time Communication)是 Google 在 2010 年以 6820 万美元收购 VoIP 软件开发商 Global IP Solutions 的 GIPS 引擎，并改名为“WebRTC”于 2011 年将其开源的旨在建立一个互联网浏览器之间的音视频和数据实时通信的平台。
## WebRTC能做什么  
在我们的日常生活中它可以用来进行一对一视频聊天、多对多的视频会议、实时的文本聊天。除了上述提到的日常生活中的应用场景，它还可以应用在医疗领域中的在线问诊/远程门诊/远程会诊，还有时下较为流行的电商互动直播解决方案、教育行业解决方案，除此之外，伴随着 5G 的快速建设，WebRTC 也为云游戏提供了很好的技术支撑。
## [WebRTC官方网址](https://webrtc.org/)
## WebRTC整体架构图
<img src="https://github.com/hanjie511/testWebRtc/blob/main/architecture.png" width="600" height="500"/>  

## WebRTC点对点通信原理
要实现两个不同网络环境（具有麦克风、摄像头设备）的客户端（可能是不同的 Web 浏览器或者手机 App）之间的实时音视频通信的难点在哪里、需要解决哪些问题？
1. 怎么知道彼此的存在也就是如何发现对方？
2. 彼此音视频编解码能力如何沟通？
3. 音视频数据如何传输，怎么能让对方看得自己？  
**对于问题1：**  
WebRTC 虽然支持端对端通信，但是这并不意味着 WebRTC 不再需要服务器。在点对点通信的过程中，双方需要交换一些元数据比如媒体信息、网络数据等等信息。我们通常称这一过程叫做：信令(signaling)。对应的服务器即信令服务器 (signaling server)。通常也有人将之称为房间服务器，因为它不仅可以交换彼此的媒体信息和网络信息，同样也可以管理房间信息，比如通知彼此 who 加入了房间,who 离开了房间，告诉第三方房间人数是否已满是否可以加入房间。
为了避免出现冗余，并最大限度地提高与已有技术的兼容性，WebRTC 标准并没有规定信令方法和协议。我在demo中采用的是 **Socket.io** 技术实现一个信令服务器。  
**对于问题2：**  
我们首先要知道的是，不同浏览器和移动终端对于音视频的编解码能力是不同的。比如: Peer-A 端支持 H264、VP8 等多种编码格式,而 Peer-B 端支持 H264、VP9 等格式。为了保证双方都可以正确的编解码，最简单的办法即取它们所都支持格式的交集-H264。在 WebRTC 中，有一个专门的协议，称为**Session Description Protocol(SDP)**,可以用于描述上述这类信息。因此参与音视频通讯的双方想要了解对方支持的媒体格式，必须要交换 SDP 信息。而交换 SDP 的过程，通常称之为媒体协商。  
**对于问题3：**  
其本质上就是网络协商的过程：参与音视频实时通信的双方要了解彼此的网络情况，这样才有可能找到一条相互通讯的链路。理想的网络情况是每个浏览器的电脑都有自己的私有公网 IP 地址，这样的话就可以直接进行点对点连接。但实际上出于网络安全和 IPV4 地址不够的考虑，我们的电脑与电脑之间或大或小都是在某个局域网内，需要**NAT(Network Address Translation, 网络地址转换)**。  
在 WebRTC 中我们使用 ICE 机制建立网络连接。那么何为 ICE？
**ICE (Interactive Connecctivity Establishment, 交互式连接建立)**，ICE 不是一种协议，而是整合了 **STUN** 和 **TURN** 两种协议的框架。其中**STUN(Sesssion Traversal Utilities for NAT, NAT 会话穿越应用程序)**，它允许位于 NAT（或多重 NAT）后的客户端找出自己对应的公网 IP 地址和端口，也就是俗称的“打洞”。但是，如果 NAT 类型是对称型的话，那么就无法打洞成功。这时候 **TURN** 就派上用场了,TURN(Traversal USing Replays around NAT)是 STUN/RFC5389 的一个拓展协议在其基础上添加了 Replay(中继)功能，简单来说其目的就是解决对称 NAT 无法穿越的问题，在 STUN 分配公网 IP 失败后，可以通过 TURN 服务器请求公网 IP 地址作为中继地址。  
###  在 WebRTC 中有三种类型的 ICE 候选者，它们分别是：
* 主机候选者
* 反射候选者
* 中继候选者  
**主机候选者**，表示的是本地局域网内的 IP 地址及端口。它是三个候选者中优先级最高的，也就是说在 WebRTC 底层，首先会尝试本地局域网内建立连接。  
**反射候选者**，表示的是获取 NAT 内主机的外网 IP 地址和端口。其优先级低于 主机候选者。也就是说当 WebRTC 尝试本地连接不通时，会尝试通过反射候选者获得的 IP 地址和端口进行连接。  
**中继候选者**，表示的是中继服务器的 IP 地址与端口，即通过服务器中转媒体数据。当 WebRTC 客户端通信双方无法穿越 P2P NAT 时，为了保证双方可以正常通讯，此时只能通过服务器中转来保证服务质量了。  
### 两台终端通信的网络交互式连接建立图如下：
<img src="https://github.com/hanjie511/testWebRtc/blob/main/NAT.png" width="600" heigth="500"/>  
  
从上图我们可以看出，在非本地局域网内 WebRTC 通过 STUN server 获得自己的外网 IP 和端口，然后通过信令服务器与远端的 WebRTC 交换网络信息。之后双方就可以尝试建立 P2P 连接了。当 NAT 穿越不成功时，则会通过 Relay server (TURN)中转。在本实践中我使用了集成了STUN SERVER和TURN SERVER的开源项目 [coturn](https://github.com/coturn/coturn) 来实现穿透服务器的搭建。  
  
### 注意：只有搭建了穿透服务器才能保证两台设备在外网的环境下进行音视频通话，如果两台设备都处于局域网中，则不需要搭建穿透服务器便能实现通信。  
### 综上对三个问题的解释我们可以用下图来说明 WebRTC 点对点通信的基本原理：
<img src="https://github.com/hanjie511/testWebRtc/blob/main/sdp.png" width="600" height="300" />
<img src="https://github.com/hanjie511/testWebRtc/blob/main/functionPicture.png" width="600" height="300" />    
 
**RTCPeerConnection 作为创建点对点连接的 API,是我们实现音视频实时通信的关键。在本文的实践中主要运用到 RTCPeerConnection 的以下方法：**   
**媒体协商方法：**    
  
> * createOffer
> * createAnswer
> * setLocalDesccription
> * setRemoteDesccription  
 
**重要事件**    

> * onicecandidate
> * onaddstream    

从上面的两图中不难发现，整个媒体协商过程可以简化为三个步骤对应上述四个媒体协商方法：  

> * 呼叫端 Amy 创建 Offer(createOffer)并将 offer 消息（内容是呼叫端 Amy 的 SDP 信息）通过信令服务器传送给接收端 Bob,同时调用 setLocalDesccription 将含有本地 SDP 信息的 Offer 保存起来
> * 接收端 Bob 收到对端的 Offer 信息后调用 setRemoteDesccription 方法将含有对端 SDP 信息的 Offer 保存起来，并创建 Answer(createAnswer)并将 Answer 消息（内容是接收端 Bob 的 SDP 信息）通过信令服务器传送给呼叫端 Amy
> * 呼叫端 Amy 收到对端的 Answer 信息后调用 setRemoteDesccription 方法将含有对端 SDP 信息的 Answer 保存起来  
经过上述三个步骤，则完成了 P2P 通信过程中的媒体协商部分，实际上在呼叫端以及接收端调用 setLocalDesccription 同时也开始了收集各端自己的网络信息(candidate)，然后各端通过监听事件 onicecandidate 收集到各自的 candidate 并通过信令服务器传送给对端，进而打通 P2P 通信的网络通道，并通过监听 onaddstream 事件拿到对方的视频流进而完成了整个视频通话过程。  
## P2P音视频通话整个功能流程图如下：
<img src="https://github.com/hanjie511/testWebRtc/blob/main/peerconnection.png" width="600" height="800" />  

## 浏览器端体验地址：[https://www.hanjie666.cn/peerconnection_onebyone/index.html](https://www.hanjie666.cn/peerconnection_onebyone/index.html)  

**使用说明：在浏览器中输入上面的网址，进入后输入房间号即可，房间号可以随意输入。通话的两端的房间号必须相同。进入第二个页面后点击“Connect Sig Server”,目前只支持主流的浏览器，如谷歌的chrome浏览器、Microsoft Edge浏览器、苹果的Safari浏览器、火狐浏览器等。**    
## Android端体验(请使用手机浏览器扫码下载)：  
<img src="https://github.com/hanjie511/testWebRtc/blob/main/qrcode.png" width="300" height="300" />  

**tips:可以在浏览器端和手机端输入相同的房间号进行测试(测试手机端和浏览器端能否互通)。测试过程中的两台设备不宜靠的太近，会产生啸叫。**   

## 项目效果图： 
<img src="https://github.com/hanjie511/testWebRtc/blob/main/testProgram.png" width="800"  height="500" />  

参考链接：[https://juejin.cn/post/6896045087659130894](https://juejin.cn/post/6896045087659130894)  




















