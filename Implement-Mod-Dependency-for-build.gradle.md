## Repositories


```gradle
repositories {
    maven { url 'https://lordanaku.jfrog.io/artifactory/anaku_mods/'}
}
```
## Dependencies
> Match version with [mods](https://www.curseforge.com/minecraft/mc-mods/anakus-status-bars-forge).

```gradle
dependencies {
	implementation fg.deobf("io.github.lordanaku:anaku_status_bars:${project.anaku_status_bars_version}")
}
```