## 1.jvm
## 2.classloader
## 3.垃圾回收
## 4.多线程
## 5.同步
### synchronized
synchronized可以修饰方法和代码块。
* 修饰在方法上，相当于
`synchronized(this或者ClassName.class){...};`这里，this和class还是有区别的，见修饰代码块。
当一个线程访问object的一个synchronized(this)同步代码块时，其他线程对object中所有其它synchronized(this)同步代码块的访问将被阻塞
注意：
`
public class SyncObjectOne {
    public synchronized void test0(){
        System.out.println(System.currentTimeMillis()+"hello,Obj One test0 start");
        try {
            Thread.sleep(1000);
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
        System.out.println(System.currentTimeMillis()+"hello,Obj One test0 end");
        return ;
    }
    public synchronized void test1(){
        System.out.println(System.currentTimeMillis()+"hello,Obj One test1");
        return ;
    }
}
`
* 修饰代码块，取决于同步对象的内容，也就是synchronized(obj)中的obj。这里的obj一般有几种：
1. 继承Object的类的对象
2. 
## 6.锁
## 7.分布式
## 8.事务
## 9.文件
## 10.序列化
## 11.网络
## 12.幂等性
## 13.错误排查
## 14.
