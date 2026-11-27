platform :ios, '15.0'

source 'https://github.com/CocoaPods/Specs.git'
source 'https://github.com/sdk-banuba/banuba-sdk-podspecs.git'

target 'quickstart_webrtc_ios' do
  # Comment the next line if you don't want to use dynamic frameworks
  use_frameworks!

  # Pods for OCCaptureDemo
  pod 'WebRTC-SDK', :podspec => 'https://raw.githubusercontent.com/webrtc-sdk/Specs/150.7871.01/WebRTC-SDK.podspec'
  pod 'BanubaSdk', '> 1'

end

post_install do |installer|
  installer.pods_project.targets.each do |target|
    target.build_configurations.each do |config|
      minimum = config.build_settings.fetch('IPHONEOS_DEPLOYMENT_TARGET', '0')
      if Gem::Version.new(minimum) < Gem::Version.new('15.0')
        config.build_settings['IPHONEOS_DEPLOYMENT_TARGET'] = '15.0'
      end
    end
  end
end
