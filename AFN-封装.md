# AFN 封装
- [https 配置和修改](https://raw.githubusercontent.com/srxboys/RXExtenstion/blob/master/srxboys/https/iOS%20%20https证书到AFN3.x配置再到成功访问%202016-12-19.pdf)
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
