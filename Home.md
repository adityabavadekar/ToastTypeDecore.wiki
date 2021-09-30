
************************************************************************
*__Welcome to the [ToastTypeDecore](https://github.com/AdityaBavadekar/ToastTypeDecore) wiki!__*
# Code for Default Usage : 

```kotlin
class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

//**USAGE START**
        ToastTypeDecore().makeSuccessToast(
        this,//Context
        "Hello, World! from ToastTypeDecore",//String main message
        null,//Int? drawable for success, `null` for Tick  default
        null,//Float? toast corner radius, `null` for default
        Color.WHITE,//Int? background color `null` for default
        false//Boolean, `false`:short time toast, `true`:long time toast
      ) 
//**USAGE END**
    }
}
```

# Code for Custom Usage : 

```kotlin
class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

//**USAGE START**
        ToastTypeDecore().makeSuccessToast(
        this,//Context
        "Hello, World! from ToastTypeDecore",//String main message
        R.drawable.ic_home_24,//Int? drawable for success, `null` for Tick  default
        60f,//Float? toast corner radius, `null` for default
        Color.BLUE,//Int? background color `null` for default
        true//Boolean, `false`:short time toast, `true`:long time toast
      ) 
//**USAGE END**
    }
}
```
>  _By Aditya Bavadekar_
************************************************************************


