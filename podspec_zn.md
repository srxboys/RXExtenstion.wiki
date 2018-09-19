## Podspec 使用
以后慢慢提取工程里面的工具

```sh
Example 1:  
    pod 'RXExtenstion', :subspecs => [
         'RXExRXUUID',
         'RXExTranslation',
         'RXExGradient',
         'RXExRXBlockTextField',
         'RXExRXPickerView'
    ]

-----------------------------------------------------------------------------

Example 2:  (Notice the subspecs in each version number)
    pod 'RXExtenstion', '0.0.0.1', :subspecs => [
         'RXExRXUUID',             
         'RXExTranslation',        
         'RXExGradient',           
         'RXExRXBlockTextField',   
         'RXExRXPickerView'        
    ]
```