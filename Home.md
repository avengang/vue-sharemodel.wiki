vue-sharemodel是vue文件的loader,目的是在整个项目中共享变量对象。在项目中只需要在变量前面加上@store，就可以像在data里面的变量一样使用。
`npm install vue-sharemodel`
在webpack配置文件里面的配置为：
`module: {
    rules: [
      {
        test: /\.vue$/,
        use : [
            {
               loader : 'vue-loader',
               options : vueLoaderConfig
            },
            { 
            	loader : 'vue-sharemodel',
            	options : {
            		filename: "mystore"
            	}
        	  }
      	]
      },`
filename的配置是为支持多项目，当多个项目的时候，可以把filename设置成变量，比如通过process.argv[process.argv.length-1]来获取命令行的参数来配置：
`module: {
    rules: [
      {
        test: /\.vue$/,
        use : [
            {
               loader : 'vue-loader',
               options : vueLoaderConfig
            },
            { 
            	loader : 'vue-sharemodel',
            	options : {
            		filename: process.argv[process.argv.length-1]
            	}
        	  }
      	]
      },`
默认情况下filename为store.js

在vue文件中如果有@store.xxx；那么xxx就自动提升成为了全项目共享的变量，而且在template里面依然可以像data里面声明的变量一样使用。
@store.xxx声明的变量不管在哪里改变，全局的@store.xxx的值都会自动改变。
在vue文件夹如果要初始化model的话使用方法window.$initShareModel(k, v),设置对象的值方法为window.$setShareModel,使用方法如同vue的$set,如果是简单对象设置方法为window.$setShareModel(k, v),如果为数组或者对象的话可以调用window.$setShareModel(obj,k,v)的方式；
