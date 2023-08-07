# 1、项目介绍
这是一款自动匹配factory的adapetr，通过实现定义好的factory，开发者只需要在factory中绑定好内容，剩余的无需管理
# 2.如何使用
2.1测试代码在app模块下，可以参考
2.2核心的在module_startadapter的模块：SmartAdapter，SmartItemViewFactory，SmartViewHolder

### SmartAdapter:核心adapter，只需要new出来，添加数据，将新增的factory新增进去
 var adapter =
            SmartAdapter<SmartViewHolder<*, *>>(
                applicationContext
            )

### SmartItemViewFactory：业务适配
是一个抽象类，需要我们去继承实现

### SmartViewHolder：创建ViewHolder，支持view绑定和databinding两种方式，需要申明绑定的变量对象



# 3.Demo



        var adapter =
            SmartAdapter<SmartViewHolder<*, *>>(
                applicationContext
            )
  adapter.addItemFactory(MyTextFactory())
   

class MyTextFactory : SmartItemViewFactory() {
    override fun getLatouy(): Int {
        return R.layout.layout_factory_view
    }


    override fun dataItemType(any: Any?): Boolean {
        if (any is String)
            return true
        return false
    }


    override fun createViewHolder(
        parent: ViewGroup?,
        inflat: LayoutInflater
    ): SmartViewHolder<MyTextFactoryFactory, String> {

        val binding = getViewBind<MyTextFactoryFactory>(parent, inflat)
        val rootView = onCreateViewHolderView(parent, inflat)

        return MyDataViewHolder(rootView, binding)
    }

    inner class MyDataViewHolder(root: View?, bind: MyTextFactoryFactory?) :
        SmartViewHolder<MyTextFactoryFactory, String>(root, bind) {
        override fun initView(context: Context?) {

        }

        override fun bindViewData(any: String?, position: Int) {
            val tyext = if (any is String)
                any.toString()
            else "为null"
            bind?.textInfo?.setText(tyext)
        }


    }

}









