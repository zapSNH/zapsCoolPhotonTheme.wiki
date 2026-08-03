An interactive configurator is available at https://zapsnh.github.io/zcpt-configurator/. To apply the settings, place the exported `user.js` file in your profile folder/directory (`Profiles` > `XXXXXXXX.profile`), launch Firefox, and then delete it afterwards.

For the WebExtension version, the configurator is can be found in the extension's option page. The settings apply after you click `Apply`.

> [!NOTE]
> Make sure you're creating these configs as a `Boolean` and not as a `String`

## Context menus
In `about:config`, if you want native (Windows) context menus, you can create:
| Config Name | Result | Image |
|-|:-:|:----:|
| `uc.contextmenu.win-10` | Windows 10 styled menu | ![image](https://github.com/zapSNH/zapsCoolPhotonTheme/assets/134786889/e4720c5f-ce0c-4178-9b5c-dc60844a265d) |
| `uc.contextmenu.win-11` | Windows 11 styled menu, Also kinda looks the GNOME context menu | ![image](https://github.com/zapSNH/zapsCoolPhotonTheme/assets/134786889/7c1c78bf-0b67-410a-85bf-133bdba1fce6) |
| `uc.contextmenu.dark` | Makes the context menu dark | ![image](https://github.com/zapSNH/zapsCoolPhotonTheme/assets/134786889/7c1c78bf-0b67-410a-85bf-133bdba1fce6) ![image](https://github.com/zapSNH/zapsCoolPhotonTheme/assets/134786889/e4720c5f-ce0c-4178-9b5c-dc60844a265d) |
| `uc.contextmenu.light` | Makes the context menu light | ![image](https://github.com/zapSNH/zapsCoolPhotonTheme/assets/134786889/3ee54b09-3c05-420c-9693-4fe5e76f8aa1) ![image](https://github.com/zapSNH/zapsCoolPhotonTheme/assets/134786889/e9a1f904-fe21-415e-9421-1d995edc1781) |

If you don't set `uc.contextmenu.light` or `uc.contextmenu.dark`, then the context menu will take the colors from the theme:

![Windows 11 style context menu with the dark Alpenglow theme](https://github.com/zapSNH/zapsCoolPhotonTheme/assets/134786889/09246fb9-66ab-4406-bc94-4e46157dd167)

## Megabar
In `about:config`, if you want to reduce the megabar or disable it, create:
| Config Name | Result | Image |
|-|:-:|:-:|
| _none_ | Default Photon Megabar | ![normal](https://github.com/zapSNH/zapsCoolPhotonTheme/assets/134786889/ef1bc738-28bf-439b-8c6f-68c188e8e942) |
| `uc.reduced-megabar` | Slightly smaller Proton-sized Megabar | ![reducedmegabar](https://github.com/zapSNH/zapsCoolPhotonTheme/assets/134786889/596e4445-ddee-49c9-a4b4-e58da184ea4a) |
| `uc.no-megabar` | No megabar | ![nomegabar](https://github.com/zapSNH/zapsCoolPhotonTheme/assets/134786889/a60585ff-d7fe-4ef1-af0c-09269160bc6b) |


## Themes
For themes where the tab color and navbar color are different (and for people who want them to be the same), go to `about:config` and create:
| Config Name | Result | Image |
|-|:-:|:-:|
| _none_ | Default behavior <br><br> Top: Theme in Proton <br> Bottom: Theme with config | ![Normal](https://github.com/zapSNH/zapsCoolPhotonTheme/assets/134786889/9e5023be-b76a-4ec1-bfcb-ec693490d4c6) |
| `uc.theme.tab-color-same-as-navbar` | Tab color takes the navbar color <br><br> Top: Theme in Proton <br> Bottom: Theme with config | ![Navbar Color](https://github.com/zapSNH/zapsCoolPhotonTheme/assets/134786889/10fdd8a3-895a-4c25-b485-9df1f22d62b4) |
| `uc.theme.navbar-color-same-as-tab` | Navbar color takes the tab color <br><br> Top: Theme in Proton <br> Bottom: Theme with config | ![Tab Color](https://github.com/zapSNH/zapsCoolPhotonTheme/assets/134786889/ceee4529-ca7a-48df-83d9-7ce11e7ded92) |

## Sidebery
There is basic support for [Sidebery](https://github.com/mbnuqw/sidebery). You can turn it on with:
| Config Name | Result | Image |
|-|:-:|:-:|
| `uc.sidebery` | Vertical Tabs | ![image](https://github.com/zapSNH/zapsCoolPhotonTheme/assets/134786889/e3514bd2-13d5-4eca-aee6-9415c0f8a97a) |

#### Notes
- You will need to insert [this](https://gist.github.com/zapSNH/1ad90c69ca59dc7139d9e0454d52728f) into Sidebery's style editor.
- To be able to switch between vertical tabs mode and normal mode, turn on `Add preface to the browser window's title if Sidebery sidebar is active` and set the preface value to `[VT] ` (incl. space at the end).
- Using `uc.reduced-megabar` or `uc.no-megabar` is recommended.
- Set the font-size to `XXS` under the Appearance section. [(where?)](https://github.com/zapSNH/zapsCoolPhotonTheme/assets/134786889/af103b3b-d8d7-4a01-93ee-2a1347dca638)
- Set the theme to `plain` under the Appearance section. [(where?)](https://github.com/zapSNH/zapsCoolPhotonTheme/assets/134786889/2df7e60f-7ecd-4821-a17c-293f2490d2c5)
- Set the density to `relaxed` under the Appearance section. [(where?)](https://github.com/zapSNH/zapsCoolPhotonTheme/assets/134786889/a3c59c99-261a-4727-8438-404a8ad98aa0)

## Bottom Tabs
In `about:config`, you can turn on bottom tabs with:
| Config Name | Result | Image |
|-|:-:|:-:|
| `uc.bottom-tabs` | Bottom Tabs | ![bottombook](https://github.com/zapSNH/zapsCoolPhotonTheme/assets/134786889/6071b70b-2ca0-4d10-89a5-c532f24f189c) |
| `uc.bottom-tabs.bookmark-on-top` | Bottom Tabs with bookmarks on top | ![topbook](https://github.com/zapSNH/zapsCoolPhotonTheme/assets/134786889/f1f72e70-c736-4ad6-a6f9-9c9b3177187c) |
| `uc.bottom-tabs.no-indent` | No indent with bottom tabs | n/a |

#### Notes
- Using `uc.reduced-megabar` or `uc.no-megabar` is recommended.

## New Tab Background
In `about:config`, you can turn on a new tab background with:
| Config Name | Result | Image |
|-|:-:|:-:|
| `uc.newtab.background` | New tab background | ![image](https://github.com/zapSNH/zapsCoolPhotonTheme/assets/134786889/1bbda37a-2577-4592-aac7-e8848cb1a30d) |

#### Notes
- For Firefox 127 (nightly) and above, you can also enable this pref without an image in the `chrome/resources` folder alongside a new tab wallpaper.
- Add `background.png` in the `resources` folder with your own PNG image.

## Full Width Tabs
In `about:config`, you can turn on full width tabs with:

| Config Name | Result | Image |
|-|:-:|:-:|
| `uc.full-width-tabs` | Full width tabs<br>Can be coupled with `uc.bottom-tabs` if you want the 🤮Safari🤮 look.| ![image](https://github.com/zapSNH/zapsCoolPhotonTheme/assets/134786889/6c965793-afb3-488e-b3b3-c6ef46905a71) |

## Styled HTML Forms
In `about:config`, you can enable HTML Form styling with:

| Config Name | Result | Image |
|-|:-:|:-:|
| `uc.style-forms` | HTML Form styling | ![uc style-forms](https://github.com/zapSNH/zapsCoolPhotonTheme/assets/134786889/9a525e46-e61b-4cdc-8cf0-2852b537f498) |

#### Notes
- May break HTML Form styling on websites.

## Revert the All Tabs Button Behavior
In `about:config`, you can revert the all tabs button behavior with:

| Config Name | Result | Image |
|-|:-:|:-:|
| `uc.revert-all-tabs-behavior` | Only shows the all tabs button when the tab bar is overflowing just like pre-Photon/early-Proton | ![uc revert-all-tabs-behavior](https://github.com/zapSNH/zapsCoolPhotonTheme/assets/134786889/b138f17c-ff00-42aa-a207-ac1eb3c31efa) |

## Always show tab close button
In `about:config`, you can always show the tab close button with:

| Config Name | Result | Image |
|-|:-:|:-:|
| `uc.always-show-close-button` | Always shows the tab close button even when the tabs are small. | ![image](https://github.com/zapSNH/zapsCoolPhotonTheme/assets/134786889/36c28d31-939a-49b4-9bcc-3adc5f2277c5) |

## Firefox quantum logos
In `about:config`, you can swap the current Firefox logos with the older ones with:

| Config Name | Result | Image |
|-|:-:|:-:|
| `uc.logo.quantum` | Pre-Firefox 70 quantum logos everywhere. | ![image](https://github.com/user-attachments/assets/0534f386-4239-4541-8cef-a83b821c9938) |
| `uc.logo.quantum.beta` | Uses the beta quantum logos. (requires `uc.logo.quantum`) | ![image](https://github.com/user-attachments/assets/2d632f87-663d-4e4e-9bc0-6cfcf7fb1eac) |
| `uc.logo.quantum.dev` | Uses the developer edition quantum logos. (requires `uc.logo.quantum`) | ![image](https://github.com/user-attachments/assets/ee9ee776-d3da-40a7-a44d-92229dd9bf3d) |
| `uc.logo.quantum.nightly` | Uses the nightly quantum logos. (requires `uc.logo.quantum`) | ![image](https://github.com/user-attachments/assets/fccfe71e-1c77-44f4-bc24-bd408f588045) |

## Toolbar Transparency 
In `about:config`, you can enable toolbar transparency effects with:

| Config Name | Result | Image |
|-|:-:|:-:|
| `uc.toolbar.transparency` | Makes the toolbar transparent to allow transparency effects such as Mica or Acrylic.<br>(effects can be configured using programs such as MicaForEveryone). | ![image](https://github.com/user-attachments/assets/b8c3576e-4636-4ee2-9ef4-010f941c7472) |

## Menu Transparency
In `about:config`, you can enable menu transparency effects with:

| Config Name | Result | Image |
|-|:-:|:-:|
| `uc.popups.transparent` | Transparent menus for Windows 11 and macOS (untested). | ![image](https://github.com/user-attachments/assets/52e97be7-cd43-45eb-885c-fe0d844d2dc1) |

#### Notes
- Set `widget.windows.mica.popups` to 2 if you're using Windows 11.

## Popup Fading
In `about:config`, you can disable menu fading effects with:

| Config Name | Result | Image |
|-|:-:|:-:|
| `uc.popups.disable-transition` | No popup fading | n/a |
## Force disable accent color on titlebar with system themes
In `about:config`, you can disable disable accent color on titlebar with system themes with:

| Config Name | Result | Image |
|-|:-:|:-:|
| `uc.toolbar.force-disable-accent-color` | Force disables toolbar accent coloring on system themes. | n/a |
