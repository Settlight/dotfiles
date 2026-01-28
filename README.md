
### 1. Installation
sudo apt update
sudo apt install git zsh -y
2. Install Oh My Zsh
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
3. Clone dotfiles repository
git clone git@github.com:Settlight/dotfiles.git ~/dotfiles
4. Create symbolic links
ln -s ~/dotfiles/zshrc ~/.zshrc
ln -s ~/dotfiles/gitconfig ~/.gitconfig
5. Reload shell
source ~/.zshrc
