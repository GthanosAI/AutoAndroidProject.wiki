## 目标：生命诚可贵，代码能少写就少写
## 核心配置文件：
[config] #工程配置
projectDir=/output/ #路径<br>
package=com.ifog.demo #包名<br>
project=Demo #项目名称<br>
[api]  #retrofit 接口<br>
domain=[dom1,dom2,dom3]<br>
method=p #p:post, g:get, d:delete, p:put, 请求方法<br>
param=r[body]|s[id]|i[ps]|l[machineId], #r:request body, s:string, i:int, l:long 请求参数<br>

### #[page1]<br>
#subPackage=home[c] c:normal, p:pull refresh, m:pull up and down,<br>
#model=HomeData<br>
#type=[a] a:adapter, mvp:mvp<br>
#view=HomeView[fdr] [f:fragment, a:activity, v:layout], [d/c:dataBinding, c:normal] ,[r:recycleView, c:normal]<br>
#presenter=HomePresenter<br>

[page1]<br>
subPackage=demo.TestFragment<br>
type=|mvp|a|<br>
view="L[[c[i,i,r,i,i],i],c[i,i]]" #xml view<br>
itemModel=model.test.TestBean<br>
itemView=[l[c[i,t]]]<br>
adapterName=LocalCabBean<br>

未完成待续。。。
