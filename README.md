# Image retrieval with AI file recognition

An iOS app for saving photos of items and finding them later using recognized details and search. The app groups capture, review, and the saved library alongside a share extension, a widget, and a recognition backend.

## Repository layout

The files below map to components in the private project. Each file is a reference placeholder. Build configuration, code, and data are kept private.

### Capture and recognition

- [`ImageLibrary/`](ImageLibrary/) — [`Capture.swift`](ImageLibrary/Capture.swift), [`QuickCapture.swift`](ImageLibrary/QuickCapture.swift), [`ReviewView.swift`](ImageLibrary/ReviewView.swift), [`ImageRecognition.swift`](ImageLibrary/ImageRecognition.swift), [`RecognitionClient.swift`](ImageLibrary/RecognitionClient.swift), [`VisualAnalysis.swift`](ImageLibrary/VisualAnalysis.swift), [`PhotoRecognitionConsent.swift`](ImageLibrary/PhotoRecognitionConsent.swift), [`PhotosAlbum.swift`](ImageLibrary/PhotosAlbum.swift)

### Library and search

- [`ImageLibrary/`](ImageLibrary/) — [`ImageLibraryApp.swift`](ImageLibrary/ImageLibraryApp.swift), [`HomeView.swift`](ImageLibrary/HomeView.swift), [`ChecklistView.swift`](ImageLibrary/ChecklistView.swift), [`LibraryViews.swift`](ImageLibrary/LibraryViews.swift), [`LibraryPolicy.swift`](ImageLibrary/LibraryPolicy.swift), [`LibraryArchive.swift`](ImageLibrary/LibraryArchive.swift), [`Models.swift`](ImageLibrary/Models.swift), [`MemoryRepository.swift`](ImageLibrary/MemoryRepository.swift), [`MemoryStore.swift`](ImageLibrary/MemoryStore.swift), [`SearchIndex.swift`](ImageLibrary/SearchIndex.swift)

### Sync and device integration

- [`ImageLibrary/`](ImageLibrary/) — [`CloudMerge.swift`](ImageLibrary/CloudMerge.swift), [`CloudSync.swift`](ImageLibrary/CloudSync.swift), [`PlaceInference.swift`](ImageLibrary/PlaceInference.swift), [`LocationService.swift`](ImageLibrary/LocationService.swift), [`LibraryShortcuts.swift`](ImageLibrary/LibraryShortcuts.swift), [`Info.plist`](ImageLibrary/Info.plist), [`ImageLibrary.entitlements`](ImageLibrary/ImageLibrary.entitlements), [`PrivacyInfo.xcprivacy`](ImageLibrary/PrivacyInfo.xcprivacy)

### Share extension and widget

- [`ShareExtension/`](ShareExtension/) — [`ShareViewController.swift`](ShareExtension/ShareViewController.swift), [`Info.plist`](ShareExtension/Info.plist), [`ShareExtension.entitlements`](ShareExtension/ShareExtension.entitlements)
- [`LibraryWidget/`](LibraryWidget/) — [`LibraryWidget.swift`](LibraryWidget/LibraryWidget.swift), [`Info.plist`](LibraryWidget/Info.plist)

### Recognition backend

- [`backend/worker/`](backend/worker/) — [`package.json`](backend/worker/package.json), [`tsconfig.json`](backend/worker/tsconfig.json)
- [`backend/worker/src/`](backend/worker/src/) — [`index.ts`](backend/worker/src/index.ts), [`config.ts`](backend/worker/src/config.ts), [`image.ts`](backend/worker/src/image.ts), [`recognition.ts`](backend/worker/src/recognition.ts), [`source.ts`](backend/worker/src/source.ts), [`usage.ts`](backend/worker/src/usage.ts)
- [`backend/worker/test/`](backend/worker/test/) — [`events.test.ts`](backend/worker/test/events.test.ts), [`recognition-installation.test.ts`](backend/worker/test/recognition-installation.test.ts)

### Project and tests

- [`ImageLibrary.xcodeproj/`](ImageLibrary.xcodeproj/) — [`project.pbxproj`](ImageLibrary.xcodeproj/project.pbxproj)
- Repository root — [`ImageLibrary.xctestplan`](ImageLibrary.xctestplan), [`Smoke.xctestplan`](Smoke.xctestplan)
- [`Config/`](Config/) — [`Debug.xcconfig`](Config/Debug.xcconfig)
- [`Tests/`](Tests/) — [`ImageLibraryUITests.swift`](Tests/ImageLibraryUITests.swift), [`ImageLibrarySmokeUITests.swift`](Tests/ImageLibrarySmokeUITests.swift), [`ChecklistTests.swift`](Tests/ChecklistTests.swift), [`CloudSyncTests.swift`](Tests/CloudSyncTests.swift), [`CoreChecks.swift`](Tests/CoreChecks.swift), [`CSVExportSafetyTests.swift`](Tests/CSVExportSafetyTests.swift)
- [`scripts/`](scripts/) — [`check-core.sh`](scripts/check-core.sh)
