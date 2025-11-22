**Ride-Sharing Flutter App**

A Flutter-based ride-sharing application implemented using the BLOC pattern. The application includes the following functionality:

- Display of taxi markers at various map locations (using static positions)
- Multiple animations throughout the interface
- Polyline rendering on maps (utilizing hardcoded data from Google Maps API)
- Cross-platform compatibility (Android & iOS)

The BLOC architecture facilitates state management and centralized data access within the project. This state management approach is officially recommended by Google for Flutter development.

**Application Preview**



![makephotogallery.net_1580238239.jpg](https://www.dropbox.com/s/dgd40s5752y2jsl/makephotogallery.net_1580238239.jpg?dl=0&raw=1)


![video.gif](https://firebasestorage.googleapis.com/v0/b/smart-ordr.appspot.com/o/ezgif.com-resize.gif?alt=media&token=3d9a010b-ba52-4045-a24e-cb3078e2a2f1)

**Dependencies**

This project integrates several open-source libraries:

- `google_maps_flutter` - Map display functionality (beta version)
- `flutter_bloc` - State management and widget independence
- `bloc` - Event handling and state distribution
- `equatable` - Model comparison utilities
- `shimmer` - Loading animation effects
- `location` - User location services (under development)

**Installation**

1. Configure your API_KEY and Firebase credentials in the Android and iOS directories
2. Execute the following command:
```bash
$ pub get
```

**Design Attribution**

UI design credits: Dibbendo Pranto

**Development**

We welcome contributions from developers. The application may contain unresolved issues or bugs that require attention.

**Development Team**

We are a distributed team specializing in open-source development and publicly accessible products. We encourage genuine contributors interested in solving practical problems through software development.
