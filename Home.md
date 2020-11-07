Welcome to the UnHookP wiki!

### 一、文本如何设置
一般的，文本设置有以下形式：

xml设置：android:text="@string/xxx"

代码设置：textview.setText(context.getString(R.string.xxx))  或 textview.setText(context.getResource.getString(R.string.xxx)) 或textview.setText(R.string.xxx)

而要做到动态资源更新，也既是若能找到非内置到APP的相同资源名，应该保证这两种设置都能生效。

### 二、代码设置如何生效
无论是textview.setText(context.getString(R.string.xxx))  或 textview.setText(context.getResource.getString(R.string.xxx)) 或textview.setText(R.string.xxx)的哪种方式，

最终都经过Resource的getText方法获得得到，那么只要能把Resource代理成定义的Resource，并重写getText方法即可。

那么Resource如何替换成自定义的Resource？

这里就涉及Context，意为意境、上下文，简单来说就是起动串联的作用。Context好比一个人的思想，有了它，一个人才能知道通过什么途径获取相关的需求。

App应用中，就是通过Context获得相关资源实例Resource，然后根据资源实例获取自己的内容展示所示。

Context的继承关系如下所示，ContextImpl类似修饰类，ContextImpl中完成对Resource实例的获取，主要通过AsssetManager.getResource获取得到。

而Activity继承自Context，因此，我们在应用中调用getResource方法实际是从Activity的getResource方法开始，通过重写Activity的getResource方法，即可完成Resource的代理。

[Context继承关系](https://github.com/zhuozp/UnHookP/blob/main/file/image2020-11-2_19-40-0.png)

我们可以自定义一个ProxyResource，并继承自Resource类，同时装饰Resource类，如下所示：

```
private static final String TAG = ProxyResource.class.getSimpleName();

    private Resources resources;
    private IUnHookPTextStrategy iUnHookPTextStrategy;
    private IUnHookPColorStrategy iUnHookPColorStrategy;
    private IUnHookPBgColorStrategy iUnHookPBgColorStrategy;
    private IUnHookPDrawableStrategy iUnHookPDrawableStrategy;

    /**
     * Create a new Resources object on top of an existing set of assets in an
     * AssetManager.
     *
     * @param assets  Previously created AssetManager.
     * @param metrics Current display metrics to consider when
     *                selecting/computing resource values.
     * @param config  Desired device configuration to consider when
     * @deprecated Resources should not be constructed by apps.
     * See {@link Context#createConfigurationContext(Configuration)}.
     */
    public ProxyResource(AssetManager assets, DisplayMetrics metrics, Configuration config, Resources resources) {
        super(assets, metrics, config);
        this.resources = resources;
    }
```

重写Resource的getText方法，从而完成动态替换

```
    @Override
    public CharSequence getText(int id) throws NotFoundException {
        String res = resources.getResourceEntryName(id);
        String desRes;
        if (!TextUtils.isEmpty(desRes = HotResManager.getInstance().getResValueWithName(res))) {
            Log.d(TAG,  "textId: " + id + " is match hot res: " + desRes);
            return desRes;
        }
        return super.getText(id);
    }
```

在Activity中使用代理ProxyResource

```
   private ProxyResource proxyResource;

    @Override
    public Resources getResources() {
        return proxyResource != null ? proxyResource : super.getResources();
    }
```

### 三、xml设置如何生效
实际上，代码设置是非常容易处理的，但是xml设置的文本，在上述的代理方案中并不能生效，因为在view创建过程中，

对布局进行解析生成TypedArray实例，通过TypeArray借助AssetManager从底层获取相关的资源。

对资源热更新的常用方法就是Hook掉AssetManager，设置相关的资源path，从而“狸猫换太子”一步到位，这样通过TypeArray借助AssetManager从底层获取相关的资源即可成功获取得到动态的资源。

但是这种Hook方式复杂度相对较高，需要保证兼容性问题，因此一种更简单，更贴合实际需求的就显得有必要。



xml设置的形式涉及到view的创建，我们的目标很明确，就是希望在创建的时候获得需要动态更新的资源ID。

无论是setContentView还是LayoutInflater等，都最终进入到inflate方法，进而执行到createViewFromTag方法中，如下：


```
View createViewFromTag(View parent, String name, Context context, AttributeSet attrs,
            boolean ignoreThemeAttr) {
        if (name.equals("view")) {
            name = attrs.getAttributeValue(null, "class");
        }

        // Apply a theme wrapper, if allowed and one is specified.
        if (!ignoreThemeAttr) {
            final TypedArray ta = context.obtainStyledAttributes(attrs, ATTRS_THEME);
            final int themeResId = ta.getResourceId(0, 0);
            if (themeResId != 0) {
                context = new ContextThemeWrapper(context, themeResId);
            }
            ta.recycle();
        }

        if (name.equals(TAG_1995)) {
            // Let's party like it's 1995!
            return new BlinkLayout(context, attrs);
        }

        try {
            View view;
            if (mFactory2 != null) {
                view = mFactory2.onCreateView(parent, name, context, attrs);
            } else if (mFactory != null) {
                view = mFactory.onCreateView(name, context, attrs);
            } else {
                view = null;
            }

            if (view == null && mPrivateFactory != null) {
                view = mPrivateFactory.onCreateView(parent, name, context, attrs);
            }

            if (view == null) {
                final Object lastContext = mConstructorArgs[0];
                mConstructorArgs[0] = context;
                try {
                    if (-1 == name.indexOf('.')) {
                        view = onCreateView(parent, name, attrs);
                    } else {
                        view = createView(name, null, attrs);
                    }
                } finally {
                    mConstructorArgs[0] = lastContext;
                }
            }

            return view;
        } catch (InflateException e) {
            throw e;

        } catch (ClassNotFoundException e) {
            final InflateException ie = new InflateException(attrs.getPositionDescription()
                    + ": Error inflating class " + name, e);
            ie.setStackTrace(EMPTY_STACK_TRACE);
            throw ie;

        } catch (Exception e) {
            final InflateException ie = new InflateException(attrs.getPositionDescription()
                    + ": Error inflating class " + name, e);
            ie.setStackTrace(EMPTY_STACK_TRACE);
            throw ie;
        }
    }
```

原本view的自动创建系统已经内置了AppCompactActivity（针对compact版本）的Factory2实现。

为了拿到View创建时对应的资源，因此我们需要把View的创建掌握在自己的手里，因此需要扩展Factory2实现，并把mFactory2设置成自定义的扩展Factory2.

如下所示：

```
LayoutInflater layoutInflater = LayoutInflater.from(this);
DecorateFactory decorateFactory = new DecorateFactory(this, proxyResource);
LayoutInflaterCompat.setFactory2(layoutInflater, decorateFactory);
```

当执行onCreateView操作的时候，拿到TypeArray实例，并拿到相关资源ID，通过资源ID替换成动态资源。以下方法即是对创建的view进行资源动态替换

```
@SuppressLint("RestrictedApi")
    public void adaptView(View view, View parent, @NonNull Context context,
                          @NonNull AttributeSet attrs, boolean inheritContext,
                          boolean readAndroidTheme) {
        if (iUnHookPTextStrategy != null && iUnHookPTextStrategy.adaptText() && view instanceof TextView) {

            int[] attrArrays = getReflectField("com.android.internal.R$styleable", "TextView");

            if (inheritContext && parent != null) {
                context = parent.getContext();
            }
            if (readAndroidTheme) {
                // We then apply the theme on the context, if specified
                context = DecorateAppCompatViewInflater.themifyContext(context, attrs, readAndroidTheme, true);
            }
            if (VectorEnabledTintResources.shouldBeUsed()) {
                context = TintContextWrapper.wrap(context);
            }
            final Theme theme = TintContextWrapper.wrap(context).getTheme();
            TypedArray a = theme.obtainStyledAttributes(attrs, attrArrays, android.R.attr.textViewStyle, 0);

            int textIdAttr = getIntReflectField("com.android.internal.R$styleable", "TextView_text");
            int hintIdAttr = getIntReflectField("com.android.internal.R$styleable", "TextView_hint");

            int textId = a.getResourceId(textIdAttr, -1);
            int hindId = a.getResourceId(hintIdAttr, -1);

            if (textId != -1) {
                String textIdName = context.getResources().getResourceEntryName(textId);
                String res;
                if (!TextUtils.isEmpty(res = HotResManager.getInstance().getResValueWithName(textIdName))) {
                    Log.d(TAG,  "textIdName: " + textIdName + " is match hot res: " + res);
                    ((TextView)view).setText(res);
                }
            }

            if (hindId != -1) {
                String textIdName = context.getResources().getResourceEntryName(hindId);
                String res;
                if (!TextUtils.isEmpty(res = HotResManager.getInstance().getResValueWithName(textIdName))) {
                    Log.d(TAG,  "textIdName: " + textIdName + " is match hot res: " + res);
                    ((TextView)view).setText(res);
                }
            }

            a.recycle();
        }
    }
```