## 背景描述
FATE-Serving在调用[在线预测接口](https://github.com/FederatedAI/FATE-Serving/wiki/%E5%9C%A8%E7%BA%BF%E9%A2%84%E6%B5%8B%E6%8E%A5%E5%8F%A3%E8%AF%B4%E6%98%8E)时，需要Guest、Host双方联合预测，Guest方对模型和特征数据进行业务处理后，接口参数中的`sendToRemoteFeatureData`会发往Host端，Host端则是通过`serving-server.properties`中配置的`OnlineDataAccessAdapter`来获取数据，交给算法模块进行计算，最终得出合并后的预测结果。
## 自定义Adapter
通常情况下，数据提供方（Host）需要自己实现与模型数据相匹配的Adapter，配置中的MockAdapter仅用于测试。
```java
public interface FeatureData {
    ReturnResult getData(Context context , Map<String, Object> featureIds);
}
```
> Context为上下文信息，用于传递请求所需参数，featureIds用于传递Guest方传递过来的特征ID
```
# adapter
OnlineDataAccessAdapter=NewAdapter
```
用户可以自由实现Adapter中的逻辑，只需要实现FeatureData接口，并修改`serving-server.properties`中`OnlineDataAccessAdapter`配置项为新增Adapter的类名即可。
> 注意：新增的Adapter需要与FeatureData在同个目录下才可生效

详情可参考：[DTest](https://github.com/FederatedAI/FATE-Serving/blob/develop-1.2/serving-server/src/main/java/com/webank/ai/fate/serving/adapter/dataaccess/DTest.java)