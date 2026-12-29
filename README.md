# BIRGE · Architecture decisions

How should the passenger app recover its ride state after a WebSocket reconnect? Start with the [decision to use The Composable Architecture](Decisions/ADR-002_TCA_vs_MVVM.md), then follow the event through the [ride reducer](https://github.com/Arsench1kk/birge-ios/blob/9df8ccc4dc5b36e50d1173e0b1c87de759e597c9/BIRGEPassenger/BIRGEPassenger/Features/Ride/RideFeature.swift). The [reconnect test](https://github.com/Arsench1kk/birge-ios/blob/9df8ccc4dc5b36e50d1173e0b1c87de759e597c9/BIRGEPassenger/BIRGEPassengerTests/RideFeatureTests.swift) records the expected behavior in `testWebSocketReconnectFetchesRide`.

## Explore the design history

| Question | Decision record |
|---|---|
| How should the app cache data locally? | [GRDB and SwiftData](Decisions/ADR-001_GRDB_vs_SwiftData.md) |
| Where do state transitions and effects belong? | [TCA and MVVM](Decisions/ADR-002_TCA_vs_MVVM.md) |
| Which UI framework should the team use? | [SwiftUI and UIKit](Decisions/ADR-003_SwiftUI_vs_UIKit.md) · [Earlier UIKit prototype](https://github.com/Arsench1kk/BIRGE) |

The [engineering notes](00_Index.md) are mostly in Russian. They capture decisions at the time of writing. Check the [current iOS project](https://github.com/Arsench1kk/birge-ios) for the latest implementation and build settings.
