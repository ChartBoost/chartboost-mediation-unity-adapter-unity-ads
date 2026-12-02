# Changelog
All notable changes to this project will be documented in this file using the standards as defined at [Keep a Changelog](https://keepachangelog.com/en/1.0.0/). This project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0).

### Version 5.0.17 *(2026-11-19)*
This version of the Unity Ads Adapter supports the following native SDK dependencies:
  * Android: `com.chartboost:chartboost-mediation-adapter-unity-ads:5.4.22.+`
  * iOS: `ChartboostMediationAdapterUnityAds: ~> 5.4.22.0`

### Version 5.0.16 *(2026-11-16)*
This version of the Unity Ads Adapter supports the following native SDK dependencies:
  * Android: `com.chartboost:chartboost-mediation-adapter-unity-ads:5.4.22.+`
  * iOS: `ChartboostMediationAdapterUnityAds: ~> 5.4.21.0`

### Version 5.0.15 *(2026-10-05)*
This version of the Unity Ads Adapter supports the following native SDK dependencies:
  * Android: `com.chartboost:chartboost-mediation-adapter-unity-ads:5.4.21.+`
  * iOS: `ChartboostMediationAdapterUnityAds: ~> 5.4.21.0`

### Version 5.0.14 *(2026-10-02)*
This version of the Unity Ads Adapter supports the following native SDK dependencies:
  * Android: `com.chartboost:chartboost-mediation-adapter-unity-ads:5.4.20.+`
  * iOS: `ChartboostMediationAdapterUnityAds: ~> 5.4.21.0`

### Version 5.0.13 *(2026-08-17)*
This version of the Unity Ads Adapter supports the following native SDK dependencies:
  * Android: `com.chartboost:chartboost-mediation-adapter-unity-ads:5.4.20.+`
  * iOS: `ChartboostMediationAdapterUnityAds: ~> 5.4.20.0`

### Version 5.0.12 *(2026-08-16)*
This version of the Unity Ads Adapter supports the following native SDK dependencies:
  * Android: `com.chartboost:chartboost-mediation-adapter-unity-ads:5.4.20.+`
  * iOS: `ChartboostMediationAdapterUnityAds: ~> 5.4.19.0`

### Version 5.0.11 *(2026-07-23)*
This version of the Unity Ads Adapter supports the following native SDK dependencies:
  * Android: `com.chartboost:chartboost-mediation-adapter-unity-ads:5.4.19.+`
  * iOS: `ChartboostMediationAdapterUnityAds: ~> 5.4.19.0`

### Version 5.0.10 *(2026-07-08)*
This version of the Unity Ads Adapter supports the following native SDK dependencies:
  * Android: `com.chartboost:chartboost-mediation-adapter-unity-ads:5.4.19.+`
  * iOS: `ChartboostMediationAdapterUnityAds: ~> 5.4.18.0`

### Version 5.0.9 *(2026-06-01)*
This version of the Unity Ads Adapter supports the following native SDK dependencies:
  * Android: `com.chartboost:chartboost-mediation-adapter-unity-ads:5.4.18.+`
  * iOS: `ChartboostMediationAdapterUnityAds: ~> 5.4.18.0`

### Version 5.0.8 *(2026-05-07)*
This version of the Unity Ads Adapter supports the following native SDK dependencies:
  * Android: `com.chartboost:chartboost-mediation-adapter-unity-ads:5.4.18.+`
  * iOS: `ChartboostMediationAdapterUnityAds: ~> 5.4.17.0`

### Version 5.0.7 *(2026-03-05)*
This version of the Unity Ads Adapter supports the following native SDK dependencies:
  * Android: `com.chartboost:chartboost-mediation-adapter-unity-ads:5.4.17.+`
  * iOS: `ChartboostMediationAdapterUnityAds: ~> 5.4.17.0`

### Version 5.0.6 *(2026-03-05)*
This version of the Unity Ads Adapter supports the following native SDK dependencies:
  * Android: `com.chartboost:chartboost-mediation-adapter-unity-ads:5.4.16.+`
  * iOS: `ChartboostMediationAdapterUnityAds: ~> 5.4.17.0`

### Version 5.0.5 *(2025-07-24)*
This version of the Unity Ads Adapter supports the following native SDK dependencies:
  * Android: `com.chartboost:chartboost-mediation-adapter-unity-ads:5.4.16.+`
  * iOS: `ChartboostMediationAdapterUnityAds: ~> 5.4.16.0`

### Version 5.0.4 *(2025-07-23)*
This version of the Unity Ads Adapter supports the following native SDK dependencies:
  * Android: `com.chartboost:chartboost-mediation-adapter-unity-ads:5.4.16.+`
  * iOS: `ChartboostMediationAdapterUnityAds: ~> 5.4.15.0`

### Version 5.0.3 *(2025-07-02)*
This version of the Unity Ads Adapter supports the following native SDK dependencies:
  * Android: `com.chartboost:chartboost-mediation-adapter-unity-ads:5.4.15.+`
  * iOS: `ChartboostMediationAdapterUnityAds: ~> 5.4.15.0`

### Version 5.0.2 *(2025-06-02)*
This version of the Unity Ads Adapter supports the following native SDK dependencies:
  * Android: `com.chartboost:chartboost-mediation-adapter-unity-ads:5.4.12.+`
  * iOS: `ChartboostMediationAdapterUnityAds: ~> 5.4.15.0`

### Version 5.0.1 *(2025-06-02)*
This version of the Unity Ads Adapter supports the following native SDK dependencies:
  * Android: `com.chartboost:chartboost-mediation-adapter-unity-ads:5.4.12.+`
  * iOS: `ChartboostMediationAdapterUnityAds: ~> 5.4.14.0`

### Version 5.0.0 *(2024-08-08)*

First version of the Chartboost Mediation Unity SDK - Unity Ads Adapter.

#Added
- Support for the following `Unity Ads` dependencies. Notice adapter dependencies are optimistic and any patches and hot-fixes will be automatically picked up.:
    * Android: `com.chartboost:chartboost-mediation-adapter-unity-ads:5.4.12.+`
    * iOS: `ChartboostMediationAdapterUnityAds ~> 5.4.12.0`
    
- `UnityAdsAdapter.cs` with Configuration Properties for `Unity Ads`.
- The following properties have been added in `UnityAdsAdapter.cs`
    * `string AdapterUnityVersion`
    * `string AdapterNativeVersion`
    * `string PartnerSDKVersion`
    * `string PartnerIdentifier`
    * `string PartnerDisplayName`
    * `bool TestMode`

- The following methods have been added in `UnityAdsAdapter.cs`
    * `void SetGDPRConsentOverride(bool gdprStatus)`
    * `void SetPrivacyConsentOverride(bool consentStatus)`
