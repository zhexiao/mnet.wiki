## CNMP
首先需要安装nodejs（https://nodejs.org/en/）
```
> npm install -g cnpm --registry=http://registry.npm.taobao.org/
```

## vuejs
```
# 初始化web
> cnpm install -g vue-cli
> vue init webpack web .

# 安装插件
> cd web
> cnpm install
> cnpm run dev
```

## vue-material
Material Component Framework for Vue.js 2 
```
> cnpm install vue-material
```
http://vuematerial.io/

配置
```
import '../static/css/material-icon.css'
import 'vue-material/dist/vue-material.css'
import VueMaterial from 'vue-material'
Vue.use(VueMaterial)

Vue.material.registerTheme('default', {
	primary: 'cyan',
	accent: 'pink'
})
```

## axios
Ajax 请求
```
> cnpm install axios
```

配置
```
import axios from 'axios'
Vue.prototype.$ajax = axios
```

## echarts
```
> cnpm install echarts 
```

配置
```
import echarts from 'echarts'
Vue.prototype.$echarts = echarts
```

## SASS
```
1. install ruby:
    https://github.com/oneclick/rubyinstaller2/releases/download/2.4.1-2/rubyinstaller-2.4.1-2-x64.exe

2. open terminal and install sass:
    gem install sass
    sass -v

3. run sass
> sass --watch sass:css --no-cache --style compressed
```

