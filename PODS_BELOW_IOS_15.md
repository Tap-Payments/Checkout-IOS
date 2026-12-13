# Pods with a minimum below iOS 15

On Xcode 27, some transitive pods still declare a minimum below iOS 15 and fail to build. Add this hook to the end of your Podfile (copied from [`CocoaPodsExample/Podfile`](CocoaPodsExample/Podfile)):

```ruby
post_install do |installer|
  installer.pods_project.targets.each do |target|
    target.build_configurations.each do |config|
      config.build_settings['IPHONEOS_DEPLOYMENT_TARGET'] = '15.0'
    end
  end
end
```
