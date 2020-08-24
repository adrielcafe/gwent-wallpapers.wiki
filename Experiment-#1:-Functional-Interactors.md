In short, Interactors (a.k.a Use Cases) in [Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html) are reusable chunks of code responsible for making the UI layer interact with the Data layer.

Interactors are located at the Domain layer and usually contains a single public function. Let's talk about two common approaches to build an Interactor (using classes and interfaces), and a third one (the functional way).

I'll use [Koin](https://github.com/InsertKoinIO/koin) in the examples below, but you can get the same result in any DI library.

### The class approach
This is the most common way to build an Interactor: we inject the repository into the class and interact with it. The example below shows how to build an Interactor with a class and how to use it in the UI layer: 
```kotlin
// Domain layer
class IsFavoriteInteractor(private val repository: FavoriteRepository) {

    operator fun invoke(wallpaper: Wallpaper): Boolean =
        repository.isFavorite(wallpaper)
}

// DI
val domainModule = module {
    single {
        IsFavoriteInteractor(repository = get())
    }
}

// UI layer
class WallpaperViewModel(private val isFavorite: IsFavoriteInteractor) : ViewModel() {

    fun ifFavoriteDoSomething(wallpaper: Wallpaper) {
        if (isFavorite(wallpaper)) {
            // Do something
        }
    }
}
```
As you can see, we can use `operator fun invoke` to treat the injected Interactor as a function, pretty cool. 

But something bothers me with this approach: sometimes the Interactor is just a proxy, it only calls the Repository and does nothing else, like the example above. That looks like a code smell to me.

### The interface approach
It's also possible to represent an Interactor with an interface. In this case, we can move its implementation to the Repository itself, avoiding the "proxy" issue.
```kotlin
// Domain layer
interface IsFavoriteInteractor {

    fun isFavorite(wallpaper: Wallpaper): Boolean
}

// Data layer
class FavoriteRepository : IsFavoriteInteractor {

    fun isFavorite(wallpaper: Wallpaper): Boolean =
        // Do something
}

// DI
val dataModule = module {
    single<IsFavoriteInteractor> {
        get<FavoriteRepository>()
    }
}

// UI layer
class WallpaperViewModel(private val isFavoriteInteractor: IsFavoriteInteractor) : ViewModel() {

    fun ifFavoriteDoSomething(wallpaper: Wallpaper) {
        if (isFavoriteInteractor.isFavorite(wallpaper)) {
            // Do something
        }
    }
}
```
A good thing about this approach is that the Repository can implement multiple Interactors, but there's a catch: the Interactor's public function can't be `operator fun invoke` or have a generic name like `execute` because will cause the [Conflicting overloads](https://discuss.kotlinlang.org/t/error-conflicting-overloads/9731) error at compile time. 

If we choose this approach, we'll loose the ability to treat the injected Interactor as a function. It's not a problem for many developers, but it also bothers me.

### The functional approach
My goal in this experiment was to have Interactors without the "proxy" problem and the ability to treat them as functions. In Kotlin, function are [first-class citizens](https://en.wikipedia.org/wiki/First-class_citizen), so why not use them, or more precisely [lambdas](https://kotlinlang.org/docs/reference/lambdas.html#lambda-expressions-and-anonymous-functions), instead of classes or interfaces?

Using a lambda like `(Wallpaper) -> Boolean` to represent an Interactor is strange at first sight, but we ca use a [typealias](https://kotlinlang.org/docs/reference/type-aliases.html) to easily identify them: `typealias IsFavoriteInteractor = (Wallpaper) -> Boolean`. Let's see the full implementation:

```kotlin
// Domain layer
typealias IsFavoriteInteractor = (Wallpaper) -> Boolean

// Data layer
class FavoriteRepository {

    val isFavorite: IsFavoriteInteractor = { wallpaper ->
        // Do something
    }
}

// DI
val dataModule = module {
    single(named<Interactor.IsFavorite>()) {
        get<FavoriteRepository>().isFavorite
    }
}

// UI layer
class WallpaperViewModel(private val isFavorite: IsFavoriteInteractor) : ViewModel() {

    fun ifFavoriteDoSomething(wallpaper: Wallpaper) {
        if (isFavorite(wallpaper)) {
            // Do something
        }
    }
}
```
*Full implementation:*
* *[favorites.kt](https://github.com/adrielcafe/gwent-wallpapers/blob/master/domain/src/main/kotlin/cafe/adriel/gwentwallpapers/domain/interactor/favorites.kt)*
* *[FavoriteRepository.kt](https://github.com/adrielcafe/gwent-wallpapers/blob/master/data/src/main/kotlin/cafe/adriel/gwentwallpapers/data/internal/repository/FavoriteRepository.kt)*
* *[module.kt](https://github.com/adrielcafe/gwent-wallpapers/blob/master/data/src/main/kotlin/cafe/adriel/gwentwallpapers/data/module.kt)*
* *[WallpapersViewModel.kt](https://github.com/adrielcafe/gwent-wallpapers/blob/master/presentation/src/main/kotlin/cafe/adriel/gwentwallpapers/presentation/internal/ui/screen/section/wallpapers/WallpapersViewModel.kt)*

About each layer:
* Domain layer: here we declare our Interactors as usual
* Data layer: like the interface approach, but the Interactors are implemented with lambdas
* DI: since the `typealias` is just an alias (really?!), it's not possible to use them to differentiate functions with the same signature at compile time. We must name our definitions, in Koin this is called [qualifier](https://doc.insert-koin.io/#/koin-core/definitions?id=definition-naming-amp-default-bindings) (a.k.a tags). Tip: you can use a `sealed class` or `enum` to group our qualifiers.
* UI layer: like the class approach, but now we're really injecting a function!

### Conclusion
The functional approach works very well, it has everything I was looking for. But it's not perfect, so far I've encountered the following issues:
* It's not possible to use [default arguments](https://kotlinlang.org/docs/reference/functions.html#default-arguments) or [named arguments](https://kotlinlang.org/docs/reference/functions.html#named-arguments) with lambdas
* We must use qualifiers to identify definitions, an extra step not required by other approaches

If you have an idea how to improve it, please [open an issue](https://github.com/adrielcafe/gwent-wallpapers/issues) and share our thoughts.  
