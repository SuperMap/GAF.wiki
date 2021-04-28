## GAF前端控件gaf-ui使用说明

gaf-ui 是基于[ Ant Design of Vue ](https://www.antdv.com/docs/vue/introduce-cn/)封装的GAF前端组件库，部分组件使用说明可以参考AntDesignVue.



### 1.gaf-ui组件列表

| 组件名称 | 组件功能 | 组件使用示例 |
| -------- | -------- | ------------ |
|          |          |              |
|          |          |              |
|          |          |              |
|          |          |              |
|          |          |              |
|          |          |              |
|          |          |              |
|          |          |              |
|          |          |              |



### 2.特别组件使用说明



 #### 2.1GafUpload组件
 > <gaf-upload text="上传" 
  :dir="001/002/" 1]
   accept=".smwu"
  path = "xxx/xxx.jpg"
  minioServiceUrl="/data-mgt/minio-service/" 
  @uploadComplate="uploadComplate" />
  
  ### API
```
 (1) multiple 是否可以选择多个文件 Boolean类型  默认值 false
 (2) text     组件显示内容        String类型   默认值 'Click to Upload'
 (3) dir      上传的目录路径      String类型   默认值 '/'  
 (4) minioServiceUrl 后台服务到resource层的路径 String类型 默认值''
 (5) partSize 断点续传分片的大小(Byte)   Number类型  默认值 5 * 1024 * 1024(填写需要大于等于此值)
 (6) multipartUploadMinSize 开启断点续传的最小文件大小(Byte) Number类型 20 * 1024 * 1024
 (6） multiple 是否可以选择多个文件 Boolean类型  默认值 false
 (7) override 默认true,直接覆盖服务器文件；false,当服务器文件已存在返回错误提醒  Boolean类型 
 (8) disablse  默认false,是否禁用按钮 Boolean类型
 (9) quickUpload 默认true,是否开启秒传，开启后会计算文件MD5值 Boolean类型 
 (10) styles  修改上传按钮a-button的style属性 String类型 
 (11) accept  默认'*' 设置文件管理器允许选择的文件类型 String类型
 (12) maxUpload 默认1 最大成功上传数量
 (13) path 指定上传到服务器的路径与文件名（非必填）,优先级高于dir参数 String类型
   (14) showUploadList 默认true, 是否展示上传列表 Boolean类型
 ```
  ### 事件
 ```
  (1)uploadComplate 上传完成后的回调 Function(file)
  (2)fileAlreadyExist 文件已存在的回调 Function(file)
```
 ## 例子2：GafIconPicker组件
> < gaf-icon-picker  placeholder="请选择图标"></ gaf-icon-picker >


### API
```
(1) placeholder 默认null 图标选择框提示文字 String类型
(2) value 图标选择的值 
```
### 事件
```
(1)change 图标选择时的回调 Function(value)
```


#### 2.3.2 gaf-map-ui 地图控件使用说明

gaf-map-ui是公共组件，在gaf-webapp中使用地图应用控件是gaf-map-ui执行yarn build后，将dist文件中的gafmapui.common.js、gafmapui.umd.js、gafmapui.umd.min.js三个js文件复制到gaf-webapp\static\iframe目录下；gaf-mapapp则是通过安装gaf-map-ui为依赖来使用的，在gaf-mapapp\package.json中安装依赖,0.2.35为gaf-map-ui的版本号，一般使用最新的

​```json
dependencies": {
	"gaf-map-ui": "^0.2.35", 
}
```

依赖加上后在集成终端执行yarn add gaf-map-ui的命令，执行完成后检查gaf-mapapp\yarn.lock文件中是否新增gaf-map-ui。

**注意：**每次升级版本后，先更改gaf-mapapp\package.json中gaf-map-ui的版本号，在执行yarn add gaf-map-ui命令。

**gaf-map-ui中的公共组件说明**

gaf-map-ui\src\components：主要存放地图控件、地图应用的功能组件，eg：地图控件中的叠加分析（src\components\GafMapAppQuery）、地图控件中的基础分析（src\components\GafMapAnalysics），基础分析中包含多种分析方法，如图：

https://raw.githubusercontent.com/sweetpotatoHYT/gaf-images/main/gaf-map-ui/2.3.2_1.png

https://raw.githubusercontent.com/sweetpotatoHYT/gaf-images/main/gaf-map-ui/2.3.2_2.png

地图控件使用gaf-map-ui中任意组件时，直接使用即可，但如果自己组合新的控件，需要先执行以下操作：

1. 在gaf-map-ui集成终端中执行 yarn link 命令
2. 在gaf-webapp集成终端中执行 yarn link gaf-map-ui命令
3. gaf-webapp启动后则直接可以查看效果

4. 在gaf-webapp\pages\map中创建一个example文件

   eg：使用common-webapp\src\components\GafMapDraggable该组件，将组件引入到example文件中的index.vue，

```vue
<template>
<gaf-map-viewer :smSceneList="smSceneList">
      <gaf-map-draggable title="拖拽盒子" :visible="true" placement="right">
      </gaf-map-draggable>
    </gaf-map-viewer>
</template>
<script>
export default {
      data() {
        return {
          smSceneList: [
            {
              resourceId: '8000',
              location: true,
              resourceLocation:
                'http://www.supermapol.com/realspace/services/3D-CBD/rest/realspace/scenes/CBD'
            }
          ]
        }
      }
    }
</script>
<style scoped lang="less">
    .draggable .header .title{
      color:#fff;
    }
    #draggable {
      background-color: var(--bg-color ,rgba(25, 40, 58, 0.6));
      border-width: 0;
      color:var(--font-color,#fff);;
      margin-left: 30px;
      padding: 0 15px 0;
      font-size: 14px;
      .ant-slider-mark-text {
        color: var(--font-color,#fff);
      }
      .sm-content,
      .sm-profile3d-content {
        background-color: transparent;
      }
      .GafMapProfile {
        .draggable {
          .header {
            background: transparent;
          }
        }
      }
    }
</style>
```

gaf-webapp启动后example文件成功显示，则将index.vue中的代码按照

common-webapp\src\map\views\monaco\EditorContent\componentData.js中的 格式，将代码移入，example文件则可删除

```js
export default {  
GafMapDraggable: {
    html: `<gaf-map-viewer :smSceneList="smSceneList">
      <gaf-map-draggable title="拖拽盒子" :visible="true" placement="right">
      </gaf-map-draggable>
    </gaf-map-viewer>
    `,
    js: `export default {
      data() {
        return {
          smSceneList: [
            {
              resourceId: '8000',
              location: true,
              resourceLocation:
                'http://www.supermapol.com/realspace/services/3D-CBD/rest/realspace/scenes/CBD'
            }
          ]
        }
      }
    }`,
    css: `
    .draggable .header .title{
      color:#fff;
    }
    #draggable {
      background-color: var(--bg-color ,rgba(25, 40, 58, 0.6));
      border-width: 0;
      color:var(--font-color,#fff);;
      margin-left: 30px;
      padding: 0 15px 0;
      font-size: 14px;
      .ant-slider-mark-text {
        color: var(--font-color,#fff);
      }
      .sm-content,
      .sm-profile3d-content {
        background-color: transparent;
      }
      .GafMapProfile {
        .draggable {
          .header {
            background: transparent;
          }
        }
      }
    }
    `
  },
}
```





