Sometimes, We cannot use data binding for a few reasons (e.g. Complicated view holder, The situation which doesn't use data binding).\
For this situation, we support Antonio without data binding.

<p align="center">
  <img src ="https://user-images.githubusercontent.com/15243641/134372911-2c71d7b8-9abb-4757-8991-46b6a3057763.png" width ="90">
</p>

# With AntonioAnnotation.
- Add dependencies in your app level build.gradle.
    ```groovy
    dependencies {
        def antonioAnnotationVersion = '0.0.6-alpha'
        implementation "io.github.naverz:antonio-annotation:$antonioAnnotationVersion"
        //For java (You must select only one of kapt, ksp and annotationProcessor)
        annotationProcessor "io.github.naverz:antonio-compiler:$antonioAnnotationVersion"
        //For kotlin kapt (You must select only one of kapt, ksp and annotationProcessor)
        kapt "io.github.naverz:antonio-compiler:$antonioAnnotationVersion"
        //For kotlin ksp (You must select only one of kapt, ksp and annotationProcessor)
        ksp "io.github.naverz:antonio-compiler:$antonioAnnotationVersion"
    }
    ```

- Implement `TypedViewHolder` (You can change this part to another [view dependencies](https://github.com/naverz/Antonio/wiki/Plug-in#view-dependencies) for ViewPager, ViewPager2).

  ```kotlin
  // TypedViewHolder implements RecyclerView.ViewHolder
  class SmallContentViewHolder(parent: ViewGroup) :
      TypedViewHolder<ContentSmallModel>(
          itemView = LayoutInflater.from(parent.context)
              .inflate(R.layout.view_holder_content_small, parent, false)
      ) {
      init {
          // onCreateView process
      }

      override fun onBindViewHolder(data: ContentSmallModel, position: Int, payloads: List<Any>?) {
          super.onBindViewHolder(data, position, payloads)
          // onBindViewHolder process
      }

      override fun onViewAttachedToWindow(viewHolder: RecyclerView.ViewHolder) {
          super.onViewAttachedToWindow(viewHolder)
      }

      override fun onViewDetachedFromWindow(viewHolder: RecyclerView.ViewHolder) {
          super.onViewDetachedFromWindow(viewHolder)
      }
  
      override fun onViewRecycled() {
          super.onViewRecycled()
      }
  }
  ```

- Create `AntonioModel` to bind the model on your view holder with `MappedWithViewDependency` in Antonio Annotation.
  ```kotlin
  @MappedWithViewDependency(viewClass = SmallContentViewHolder::class)
  data class ContentSmallModel(
    val id: String,
    @DrawableRes val iconRes: Int,
    val price: Int,
    val onClick: (id: String) -> Unit,
    val onLongClick: (id: String) -> Boolean,
    val selectedIds: LiveData<Set<String>>
  ):AntonioModel
  ```

- Declare `AntonioAdapter` (or `AntonioListAdapter`) and Set adapter with your data to RecyclerView.
  ```kotlin
   private fun initAdapter(){
       // You also can specify the type of Antonio model for the adapter, if you don't need various view types.
       // e.g., AntonioAdapter<ContentSmallModel>()
        binding.recyclerView.adapter =
            AntonioAdapter<AntonioModel>().apply { currentList = viewModel.antonioModels }
        // Don't forget to set the layout manager to your recycler view :)
        binding.recyclerView.layoutManager = GridLayoutManager(context,4)
        viewModel.onDataSetChanged.observe(this) {
            binding.recyclerView.adapter?.notifyDataSetChanged()
        }
   }
  ```

- After the first build, Put init code for the annotation on Application's onCreate or Launch activity's onCreate.

    ```kotlin
    fun initialize(){
         AntonioAnnotation.init()
    }
    ```

<p align="center">
  <img src ="https://user-images.githubusercontent.com/15243641/134373020-e7b1f23d-1b10-406c-b180-63acdcb27215.png" width ="200">
</p>


## Preconditions for the annotation
* `TypedViewHolder`, `PagerViewDependency`, `AntonioFragment` are supported.
  ```kotlin
    @MappedWithViewDependency(
        // It can use the class that is implemented by one of the three classes above only.
        viewClass = SmallContentViewHolder::class)

  ```
* TypedViewHolder must have only one viewGroup parameter on their constructor.
  * e.g., 
    ```kotlin 
    class SmallContentViewHolder(
        // Require view group only for the constructor's parameter.
        parent: ViewGroup
    ) :
        TypedViewHolder<ContentSmallModel>(
            itemView = LayoutInflater.from(parent.context)
                .inflate(R.layout.view_holder_content_small, parent, false)
        ) {
    }
    ```
* PagerViewDependency constructor, Fragment constructor must not have any parameters.
* If you need additional parameters for the view dependency constructor, You can link manually [without Antonio annotation](#without-antonio-annotation) 

# Without Antonio annotation.

- Implement `TypedViewHolder` (You can change this part to another [view dependencies](https://github.com/naverz/Antonio/wiki/Plug-in#view-dependencies) for ViewPager, ViewPager2).

  ```kotlin
  // TypedViewHolder implements RecyclerView.ViewHolder
  class SmallContentViewHolder(parent: ViewGroup) :
      TypedViewHolder<ContentSmallModel>(
          itemView = LayoutInflater.from(parent.context)
              .inflate(R.layout.view_holder_content_small, parent, false)
      ) {
      init {
          // onCreateView process
      }

      override fun onBindViewHolder(data: ContentSmallModel, position: Int, payloads: List<Any>?) {
          super.onBindViewHolder(data, position, payloads)
          // onBindViewHolder process
      }

      override fun onViewAttachedToWindow(viewHolder: RecyclerView.ViewHolder) {
          super.onViewAttachedToWindow(viewHolder)
      }

      override fun onViewDetachedFromWindow(viewHolder: RecyclerView.ViewHolder) {
          super.onViewDetachedFromWindow(viewHolder)
      }
  
      override fun onViewRecycled() {
          super.onViewRecycled()
      }
  }
  ```
- Create the model which is implemented `AntonioModel` to bind the model on your view holder.
  ```kotlin
  data class ContentSmallModel(
    val id: String,
    @DrawableRes val iconRes: Int,
    val price: Int,
    val onClick: (id: String) -> Unit,
    val onLongClick: (id: String) -> Boolean,
    val selectedIds: LiveData<Set<String>>
  ):AntonioModel
  ```



- Link your view holder with the model class with the global container
    ```kotlin
    AntonioSettings.viewHolderContainer.add(
       ContentSmallModel::class.java,
       ViewHolderBuilder { parent ->
           return@ViewHolderBuilder SmallContentViewHolder(parent)
       }
    )
    ```

- Declare `AntonioAdapter` (or `AntonioListAdapter`) and Set adapter with your data to RecyclerView.
  ```kotlin
   private fun initAdapter(){
       // You also can specify the type of Antonio model for the adapter, if you don't need various view types.
       // e.g., AntonioAdapter<ContentSmallModel>()
        binding.recyclerView.adapter =
            AntonioAdapter<AntonioModel>().apply { currentList = viewModel.antonioModels }
        // Don't forget to set the layout manager to your recycler view :)
        binding.recyclerView.layoutManager = GridLayoutManager(context,4)
        viewModel.onDataSetChanged.observe(this) {
            binding.recyclerView.adapter?.notifyDataSetChanged()
        }
   }
  ```

- (Optional) If you don't want to share your view holder globally, You can also use a local container when you create your Adapter. 
   ```kotlin 
    private fun linkAntonio() {
        val localContainer = ViewHolderContainer().add(ContentSmallModel::class.java,
            ViewHolderBuilder { parent ->
                return@ViewHolderBuilder SmallContentViewHolder(parent)
            }
        )
        binding.recyclerView.layoutManager = GridLayoutManager(context,4)
        binding.recyclerView.adapter =
            AntonioAdapter(viewHolderContainer = localContainer)
    }
   ```


<p align="center">
  <img src ="https://user-images.githubusercontent.com/15243641/134373020-e7b1f23d-1b10-406c-b180-63acdcb27215.png" width ="200">
</p>