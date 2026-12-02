# Native UI shells on mobile, Compose Multiplatform on web

Business logic is shared in Kotlin Multiplatform. UI is native per platform: Jetpack Compose on Android, SwiftUI on iOS. Web deliberately deviates from "native shell": it reuses the Android Compose UI through Compose Multiplatform (Wasm) instead of a separate React/Kotlin-JS UI, because a hand-built third UI is not worth it for a single-household app.
