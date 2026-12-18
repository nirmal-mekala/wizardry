# Finalizing Setup

While the script will get you most of the way there, some setup remains. To
get things _just right_, follow these steps. You can even copy this file
to create an easy checklist.

## Neovim

- [ ] Open `neovim` and let lazy.nvim install plugins.

## Alfred

- [ ] Disable command + space triggering spotlight search.
- [ ] Configure command + space to trigger Alfred.
- [ ] (Ensure Alfred will start on launch.)

## Karabiner

- [ ] Open Karabiner and allow input monitoring. (If Karabiner doesn’t
      show up in the Privacy tab, check out the GitHub issues below for
      a workaround.)

- https://github.com/pqrs-org/Karabiner-Elements/issues/3011
- https://github.com/pqrs-org/Karabiner-Elements/issues/1867

## Zen

- [ ] Make default browser.
- [ ] Use duckduckgo.
- [ ] Remove everything but search bar from new tab page.

### Configure Zen Extensions

- [ ] Install Bitwarden (allow in private tabs)
- [ ] Install AdBlocker Ultimate (allow in private tabs)
- [ ] Install Blocksite (block youtube.com, do not allow in private tabs)
- [ ] Install Vimium

## Rectangle

- [ ] Configure to start at login.
- [ ] Set up to use vimlike keybindings (control + option +) hjkl for left, down, up, right, and i top right u top left m bottom left , bottom
      right
- [ ] Use a 10px gap

## Pensieve

- [ ] Clone pensieve directory.

## Hidden Bar

- [ ] Set to start on login.
- [ ] Set to use full menu bar.

## Rogue Amoeba

- [ ] Install the version of Soundsource that I have a license for
- [ ] Install the version of Loopback that I have a license for

## Docker Config

- [ ] Change docker detach keys: `~/.docker/config.json` > `detachKeys: 'ctrl-q,q'`
