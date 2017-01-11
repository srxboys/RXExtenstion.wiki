# AFN 封装
- [https 配置和修改](https://github.com/srxboys/RXExtenstion/blob/master/srxboys/https/iOS%20%20https%E8%AF%81%E4%B9%A6%E5%88%B0AFN3.x%E9%85%8D%E7%BD%AE%E5%86%8D%E5%88%B0%E6%88%90%E5%8A%9F%E8%AE%BF%E9%97%AE%202016-12-19.pdf)
- post请求
```objc
/**
 * @author ----------srxboys, 16-03-01 12:03:55
 *
 * @brief 请求数据接口，block返回结果
 *
 * @param paramsDict   请求参数(字典)
 * @param successBlock 请成功，以block形式返回
 * @param failureBlock 请求失败，以block形式返回
 * @param showHUD      是否显示 加载的状态【转圈】
 */
+ (void)postReqeustWithParams:(NSDictionary*)paramsDict
                 successBlock:(void (^)(Response * responseObject))successBlock
                 failureBlock:(void (^)(NSError * error))failureBlock
                      showHUD:(BOOL)showHUD loadingInView:(UIView *)view;
````

- upload 上传请求
```objc
/**
 *  @author srxboys, 16-03-25 15:03:46
 *
 *  @brief 上传文件并请求接口
 *
 *  @param paramsDict      请求参数(字典)
 *  @param uploadParamsDIY 上传文件/多文件到服务器的文件设置(自定义)
 *  @param successBlock    请成功，以block形式返回
 *  @param failureBlock    请求失败，以block形式返回
 *  @param showHUD         是否显示 加载的状态【转圈】
 */
+ (void)UploadDIYRequestWithParams:(NSDictionary*)paramsDict
                   uploadParamsDIY:(void (^)(id <AFMultipartFormData> formData))uploadParamsDIY
                      successBlock:(void (^)(Response * responseObject))successBlock
                      failureBlock:(void (^)(NSError * error))failureBlock
                           showHUD:(BOOL)showHUD loadingInView:(UIView *)view;


````

- remove 请求
```objc
//移除请求
+ (void)removeRequestWithParams:(NSDictionary *)paramsDict;
````
