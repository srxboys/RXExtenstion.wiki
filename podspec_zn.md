## Podspec 使用
以后慢慢提取工程里面的工具

```sh
Example 1:  
    pod 'RXExtenstion', :subspecs => [
         'RXExComment',
         'RXExRXUUID',
         'RXExTranslation',
         'RXExGradient',
         'RXExRXBlockTextField',
         'RXExRXPickerView'
    ]

-----------------------------------------------------------------------------

Example 2:  (Notice the subspecs in each version number) 选择某个版本号的代码
    pod 'RXExtenstion', '0.0.0.1', :subspecs => [
         'RXExComment',
         'RXExRXUUID',             
         'RXExTranslation',        
         'RXExGradient',           
         'RXExRXBlockTextField',   
         'RXExRXPickerView'        
    ]
```

---

> ### 说明
- `RXExComment`           *通用的[包括:UIColor(颜色处理)、random(随机假数据)]*
- `RXExRXUUID`            *设备唯一标识符*             
- `RXExTranslation`       *类型转换*       
- `RXExGradient`          *颜色渐变* 
- `RXExRXBlockTextField`  *TextField的代理采用`block`形式*
- `RXExRXPickerView`      *滚动选择器*