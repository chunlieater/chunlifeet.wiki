一看到这标题，大家可能会嗤之一笑，因为Update和LateUpdate的执行顺序应该是一件非常明了的事情，既然都叫LateUpdate了难道还能在Update之前执行不成？

回答这个问题之前，我们来看一张Unity的执行顺序图：

![](https://img-blog.csdn.net/20170916215014999?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQvZmR5c2hsaw==/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/Center)

　　这边也明确的表明了Update一定在LateUpdate之前执行，我们可以先写些代码来测试一下：

public class OldCom : MonoBehaviour {
 
	// Use this for initialization
	void Start () {
        Debug.Log("OldCom Start Func Time is :" + Time.time);
        gameObject.AddComponent<NewCom>();
    }
	
	// Update is called once per frame
	void Update () {
        Debug.Log("OldCom Update Func Time is :" + Time.time);
    }
 
    void LateUpdate()
    {
        Debug.Log("OldCom LateUpdate Func Time is :" + Time.time);
    }
 
    public void OnClick()
    {
        gameObject.AddComponent<NewCom>();
        Debug.Log("OldCom OnClick Func Time is :" + Time.time);
    }
}
　　这是第一个类，在累的Start、Update、LateUpdate、OnClick(点击button按钮)都有打印相应的时间，在start函数中增加一个新的component——NewCom，NewCom代码如下：
public class NewCom : MonoBehaviour {
 
    // Use this for initialization
    void Awake()
    {
        Debug.Log("---------------------NewCom Awake Func Time is :" + Time.time);
    }
 
    void Start()
    {
        Debug.Log("NewCom Start Func Time is :" + Time.time);
    }
 
    // Update is called once per frame
    void Update()
    {
        Debug.Log("NewCom Update Func Time is :" + Time.time);
    }
 
    void LateUpdate()
    {
        Debug.Log("NewCom LateUpdate Func Time is :" + Time.time);
    }
}
　　与OldCom一样，也是将各个函数的时间节点打印出来。因为log量有点大，Awake的log是方便查看。
　　在Start添加NewCom的结果也与预想的一样：



　　NewCom的相关代码在添加的那帧就执行了，并且Update确实在LateUpdate之前调用。但是，如果是在Onclick，也就是按钮按下的时候添加NewCom结果可就不一样了！如图：



　　在添加的那帧调用了NewCom的Start函数后紧接着依次调用了OldCom和NewCom的LateUpdate函数！NewCom的Update就这样被吃了！！等第一次调用NewCom的Update的时候时间已经来到了0.631，也就是说已经是下一帧的事了。

　　有兴趣的同学可以再去试试，看看有没有其他情况下AddComponent会造成上述情况。不过不管如何，我们要记住的是，LateUpdate的代码不要和Update的逻辑有着强烈的先后逻辑关系，不然有可能造成某些非必先的bug，就不太好查咯。

　　这个问题，已经反馈给Unity，不懂会不会在以后的版本修复这个问题。



///////////////////

* 自己研究经验总结：  
* 从自动寻路出现的bug总结unity的调用顺序有以下规律
* update    
* animator   
* lateUpdate   
* navMeshAgent   
* onGui   
依次执行，寻路的目标指定函数和距离检测函数应该分别放在navMeshAgent的前后。
* 所以如果把寻路的指定目标函数放在 animator中时，如果检测距离函数在lateUpdate中就会出现距离为零的情况，而如果把寻路指令目标函数放在on Gui中，那么就算把距离检测函数在update中也是无济于事的。