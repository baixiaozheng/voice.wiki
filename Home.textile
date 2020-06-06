
1.需求场景
    有一个电话录音文件转换成文字的需求，经过研究决定使用阿里OSS（对象存储）和智能语音交互实现功能。
2.名词解释
OSS：阿里云对象存储服务（Object Storage Service，简称 OSS），是阿里云提供的海量、安全、低成本、高可靠的云存储服务。
Bucket：存储空间。存储空间是用于存储对象（Object）的容器，所有的对象都必须隶属于某个存储空间。存储空间具有各种配置属性，包括地域、访问权限、存储类型等。可以根据实际需求，创建不同类型的存储空间来存储不同的数据。
Endpoint：Endpoint 表示 OSS 对外服务的访问域名。
AccessKey：访问密钥。AccessKey（简称 AK）指的是访问身份验证中用到的 AccessKeyId 和 AccessKeySecret。
智能语音交互：（Intelligent Speech Interaction），是基于语音识别、语音合成、自然语言理解等技术，为企业在多种实际应用场景下，赋予产品“能听、会说、懂你”式的智能人机交互体验。
3.技术架构
springboot+thymeleaf+layui+mysql