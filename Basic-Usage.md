# Basic Usage

There are four steps for RecyclerView (ViewPager, ViewPager2 also supported)

  1. Implement `AntonioModel` to bind model on your view holder.
  <p align="center">
  <img src ="https://user-images.githubusercontent.com/15243641/134372911-2c71d7b8-9abb-4757-8991-46b6a3057763.png" width ="90">
 </p>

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
  2. Implement `TypedViewHolder`. (You can skip this step [with Antonio data binding](Data-binding))
  ```kotlin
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
  3. Link `AntonioModel` and `TypedViewHolder` with `DependencyBuilder` on the global container. (You can skip this step [with Antonio Annotation](#with-antonio-annotation))
  ```kotlin
    private fun linkAntonio() {
        AntonioSettings.viewHolderContainer.add(
            ContentSmallModel::class.java,
            ViewHolderBuilder { parent ->
                return@ViewHolderBuilder SmallContentViewHolder(parent)
            })
    }
  
  ```
  4. Declare `AntonioAdapter` (or `AntonioListAdapter`) and Set adapter with your data to RecyclerView.
  ```kotlin
   private fun initAdapter(){
       // You also can specify the type of Antonio model for the adapter, if you don't need various view types.
       // e.g., AntonioAdapter<ContentSmallModel>()
        binding.recyclerView.adapter =
            AntonioAdapter<AntonioModel>().apply { currentList = viewModel.antonioModels }
        viewModel.onDataSetChanged.observe(this) {
            binding.recyclerView.adapter?.notifyDataSetChanged()
        }
   }
  
  ```
  <p align="center">
  <img src ="https://user-images.githubusercontent.com/15243641/134373020-e7b1f23d-1b10-406c-b180-63acdcb27215.png" width ="200">
 </p>


# With Antonio Annotation
You can skip linking `AntonioModel` and `View dependency` with `antonio-annotations`

## How to use

Declare `MappedWithViewDependency` annotation on your `AntonioModel` class
```kotlin
@MappedWithViewDependency(viewClass = SmallContentViewHolder::class)
data class ContentSmallModel(
    val id: String,
    @DrawableRes val iconRes: Int,
    val price: Int,
    val onClick: (id: String) -> Unit,
    val onLongClick: (id: String) -> Boolean,
    val selectedIds: LiveData<Set<String>>
) : AntonioModel 
```
Write `AntonioAnnotation.init` on the place where the app is initialized. (e.g., Application.onCreate)
```kotlin
AntonioAnnotation.init()
```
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
* If you need additional parameters for the view dependency constructor, You can link manually like [Basic Usage, Step 3](#basic-usage) 
