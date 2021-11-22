## How to use

### Basic Usage
```kotlin
    // in ViewModel
    private val gridState = RecyclerViewState<AntonioModel>()
    private fun onGridRefreshed() {
        gridState.currentList.clear()
        gridState.currentList.addAll(count = 7)
        gridState.notifyDataSetChanged()
    } 
    // in Fragment or Activity
    private fun initState(){
        // Extension is ready!
        binding.recyclerView.setState(viewModel.recommendGridState)
    }
    
```
<img src ="https://user-images.githubusercontent.com/15243641/141157947-64c65836-8300-46b7-9c0c-146246e02cff.png" width ="400">

### Additional classes for the state are ready!

* [RecyclerViewState](https://github.com/naverz/Antonio/blob/master/antonio-core/src/main/java/io/github/naverz/antonio/core/state/RecyclerViewState.kt)
* [SubmittableRecyclerViewState](https://github.com/naverz/Antonio/blob/master/antonio-core/src/main/java/io/github/naverz/antonio/core/state/SubmittableRecyclerViewState.kt)
* [ViewPagerState](https://github.com/naverz/Antonio/blob/master/antonio-core/src/main/java/io/github/naverz/antonio/core/state/SubmittableRecyclerViewState.kt)


## Why AdapterView cannot be expressed as a state in your view model.
It would be not so easy to make AdapterView as a state in your view model because of some reasons as follows.

- AdapterView needs to be notified.
   - It could be expressed as a live data or state flow if you only need `NotifyDataSetChanged` or `SubmitList`. But sometimes you need to notify specific indices for some reason (e.g, Fast inserted chat in streaming). For this situation, You need to make another model for each notifying action.  

        <img src ="https://user-images.githubusercontent.com/15243641/141052185-61c1f2f4-36d5-421d-8075-0bd4cb26f18e.png" width ="800">
        <img src ="https://user-images.githubusercontent.com/15243641/141050379-65e3274e-2c7f-44b4-981f-b0e59ac64abd.png" width ="800">
    
    - If there are lots of AdapterViews in one screen, It needs the same amount of models for the notifying action.
    
        <img src ="https://user-images.githubusercontent.com/15243641/141051657-f8662f1e-8c23-4aeb-a3ce-4f5f3cfda996.png" width ="800">

- Adapter cannot be inside your view model.
   - You might think it would be an easy solution to put the adapter in your view model for this situation. But It's not a good solution in terms of test code because of Android framework dependencies on Adapter. 

        <img src ="https://user-images.githubusercontent.com/15243641/141052910-36110e37-eeb7-4c06-a124-86a60da863b1.png" width ="800">
 
## Dependency injection

We inject dependencies for adapter notify APIs with Interface to RecyclerViewState, ViewPagerState for solving [the problems](https://github.com/naverz/Antonio/wiki/AdapterView-state-(RecyclerView,-ViewPager)#why-adapterview-cannot-be-expressed-as-a-state-in-your-view-model).\
Now You just notify in your view model and you also write some test code for your view model!

 <img src ="https://user-images.githubusercontent.com/15243641/141054050-997abba7-aa90-45b5-a61e-a574419b1707.png" width ="800">
 <img src ="https://user-images.githubusercontent.com/15243641/141155251-0b2dc2d6-b2dc-48d8-b0c6-32436493568e.png" width ="300">
 <img src ="https://user-images.githubusercontent.com/15243641/141160477-e8108eab-25e2-4858-8955-3c7d50ebc086.gif" width ="800" >

## For test code. 
You need to change the global thread executor builder first for your test code!

```kotlin 
val executorForTest= Executors.newSingleThreadExecutor()
AntonioSettings.setExecutorBuilder { executorForTest }
```
    