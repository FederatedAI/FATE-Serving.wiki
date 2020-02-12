## Adapter
FATE-Serving在联合预测时，当Guest方处理完相关逻辑后，会将特征数据发往Host端，Host端则是通过Adapter来获取数据，进行联合预测。
## 自定义Adapter
```java
public interface FeatureData {
    ReturnResult getData(Context context , Map<String, Object> featureIds);
}
```
> Context为上下文信息，用于传递请求所需参数，featureIds用于传递Guest方传递过来的特征数据

自定义Adapter仅需实现FeatureData接口，并修改`OnlineDataAccessAdapter`配置项为新增Adapter即可，详情可参考：[MockAdapter](https://github.com/FederatedAI/FATE-Serving/blob/develop-1.2/serving-server/src/main/java/com/webank/ai/fate/serving/adapter/dataaccess/MockAdapter.java)