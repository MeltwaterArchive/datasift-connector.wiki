These steps are more or less the same as whats listed in the README, but in this case we'll use brew to install packages and plugins where we can

1. Install `brew-cask` and use this to install Vagrant and VirtualBox: 

  ```
  brew tap phinze/homebrew-cask && brew install brew-cask; brew cask install vagrant virtualbox
  ```
2. Install ChefDK for OS X from [downloads.chef.io](https://downloads.chef.io/chef-dk/mac/)
3. Install the required Vagrant plug-ins:

  ```
  vagrant plugin install vagrant-omnibus vagrant-berkshelf
  ```
4. `vagrant up`
5. Wait. The installation process took me ~15 minutes on a top spec 2015 Macbook Pro
6. Continue by following the subsequent steps in the [Local Quick Start Guide](#quick-start---local-development)