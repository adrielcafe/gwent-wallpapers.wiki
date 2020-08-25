I agree that [Activities and Fragments aren't UI elements](https://techyourchance.com/activities-android/), and based on this nice [series of posts about MVC](https://techyourchance.com/mvc-android-1/) I came up with the following rules:
* Activities must not contain any UI logic
* UI components must be standalone classes (not a Fragment or custom view)
* UI components must be independent from each other
* Reusability is not the focus here (see [Adapter DSL with reusable UI components](https://github.com/adrielcafe/gwent-wallpapers/wiki/Experiment-%233:-Adapter-DSL-with-reusable-UI-components))

### Single Activity app
[Single Activity apps](https://medium.com/rosberryapps/a-single-activity-android-application-why-not-fa2a5458a099) aren't the focus of this experiment, but are part of it. I'm using a [ViewFlipper](https://developer.android.com/reference/android/widget/ViewFlipper) to switch between views and a [BottomAppBar](https://developer.android.com/reference/com/google/android/material/bottomappbar/BottomAppBar) to control the navigation:
```xml
<androidx.coordinatorlayout.widget.CoordinatorLayout>

    <ViewFlipper>

        <include
            android:id="@+id/wallpapersSection"
            layout="@layout/section_wallpapers"/>

        <include
            android:id="@+id/settingsSection"
            layout="@layout/section_settings"/>

        <include
            android:id="@+id/aboutSection"
            layout="@layout/section_about"/>

    </ViewFlipper>

    <com.google.android.material.bottomappbar.BottomAppBar
        android:id="@+id/navigation"/>

</androidx.coordinatorlayout.widget.CoordinatorLayout>
```
*Full implementation on [screen_home.xml](https://github.com/adrielcafe/gwent-wallpapers/blob/master/presentation/src/main/res/layout/screen_home.xml)*

My Activity is pretty simple, it just:
1. Inflates the root view (I'm using [ViewBinding](https://developer.android.com/topic/libraries/view-binding))
2. Initializes the UI components
```kotlin
class HomeActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        ScreenHomeBinding.inflate(inflater).apply {
            setupScreen(this)
            setContentView(root)
        }
    }

    private fun setupScreen(binding: ScreenHomeBinding) {
        HomeScreen(binding)

        WallpapersSection(binding.wallpapersSection)
        SettingsSection(binding.settingsSection)
        AboutSection(binding.aboutSection)
    }
}
```
*Full implementation on [HomeActivity.kt](https://github.com/adrielcafe/gwent-wallpapers/blob/master/presentation/src/main/kotlin/cafe/adriel/gwentwallpapers/presentation/internal/ui/HomeActivity.kt)*

### Standalone UI components
I have two categories of UI components:
1. Screen: controls the app navigation (there's only one screen per app)
2. Section: controls its own UI, they are located inside the `ViewFlipper` (we can have multiple sections per app)

My UI component is a standalone class that uses a ViewBinding instance to control the UI. I inject functionalities into it ([composition](https://en.wikipedia.org/wiki/Composition_over_inheritance)), that way I can keep it small and easy to maintain.
```kotlin
class HomeScreen(private val binding: ScreenHomeBinding) {

    init {
        setupViews()
    }

    private fun setupViews() {
        binding.navigation.apply {
            // Setup
        }
    }
}
```
*Full implementation on [HomeScreen.kt](https://github.com/adrielcafe/gwent-wallpapers/blob/master/presentation/src/main/kotlin/cafe/adriel/gwentwallpapers/presentation/internal/ui/screen/HomeScreen.kt)*

### Navigation
It's very simple to navigate between sections using a `ViewFlipper`:
1. Create an `enum` with all your sections (order is important here)
2. Create the extension functions `ViewFlipper.navigate()` and `ViewFlipper.currentSection`
3. There's no step #3, It's done!
```kotlin
enum class ScreenSection {
    WALLPAPERS,
    SETTINGS,
    ABOUT
}

val ViewFlipper.currentSection : ScreenSection
    get() = ScreenSection.values()[displayedChild]

fun ViewFlipper.navigate(section: ScreenSection) {
    if (displayedChild != section.ordinal) {
        displayedChild = section.ordinal
    }
}

class HomeScreen(private val binding: ScreenHomeBinding) {

    private fun navigateTo(section: ScreenSection) {
        binding.sectionContainer.navigate(section)
    }
}
```

Of course, this is a minimalist implementation, but it fits all my app needs. If you need more features (routes, backstack, deeplink) take a look at these great libraries: [cicerone](https://github.com/terrakok/Cicerone), [simple-stack](https://github.com/Zhuinden/simple-stack), [scene](https://github.com/bytedance/scene), [magellan](https://github.com/wealthfront/magellan). 

### Communication
I said before that UI components should be independent of each other, but they can still communicate indirectly. Some options are: [Observer pattern](https://en.wikipedia.org/wiki/Observer_pattern) (Custom Listeners, [Observable](https://developer.android.com/reference/kotlin/java/util/Observable)) or [Publish-Subscribe pattern](https://en.wikipedia.org/wiki/Publish%E2%80%93subscribe_pattern) (a.k.a EventBus). I'm using [Broker](https://github.com/adrielcafe/broker) for that:
```kotlin
class HomeViewModel(
    private val toggleFavorite: ToggleFavoriteInteractor,
    private val eventPublisher: BrokerPublisher
) : ViewModel() {
    
    fun toggleFavorite(wallpaper: Wallpaper) {
        val favorite = toggleFavorite(wallpaper)

        // HomeScreen's ViewModel publishes an event
        eventPublisher.publish(WallpaperEvent.FavoriteChanged(wallpaper, favorite))
    }
}

class WallpapersSection(private val binding: SectionWallpapersBinding) : KoinComponent {

    private val eventSubscriber by inject<BrokerSubscriber>()

    init {
        setupViews()
        setupListeners()
    }

    private fun setupListeners() {
        // WallpapersSection subscribes to that event
        eventSubscriber.subscribe<WallpaperEvent.FavoriteChanged>(binding.activity) { event ->
            // Do something
        }
    }
}
```

If you decide to use a Pub-Sub/EventBus like the example above, please read this [great article](https://techyourchance.com/event-bus/) on this powerful pattern.

### Conclusion
I really liked the result of this experiment, it looks very extensible so far. Can't wait to use it on a bigger project!
