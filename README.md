# :milk_glass: Milk Shader

[![GitHub issues](https://img.shields.io/github/issues/analogfeelings/milkshader?label=Issues&style=flat-square&logo=github)](https://github.com/AnalogFeelings/MilkShader/issues)
[![GitHub Issues or Pull Requests](https://img.shields.io/github/issues-pr/analogfeelings/milkshader?style=flat-square&label=Pull%20Requests&logo=github)](https://github.com/AnalogFeelings/MilkShader/pulls)
[![GitHub Repo stars](https://img.shields.io/github/stars/analogfeelings/milkshader?label=Stargazers&style=flat-square&logo=github)](https://github.com/AnalogFeelings/MilkShader/stargazers)
[![Steam Downloads](https://img.shields.io/steam/downloads/3452733745?style=flat-square&logo=steam&label=Steam%20Downloads)](https://steamcommunity.com/sharedfiles/filedetails/?id=3452733745)
[![GitHub](https://img.shields.io/github/license/analogfeelings/milkshader?label=License&style=flat-square&logo=opensourceinitiative&logoColor=white)](https://github.com/AnalogFeelings/MilkShader/blob/master/LICENSE.txt)
[![GitHub commit activity](https://img.shields.io/github/commit-activity/w/analogfeelings/milkshader?label=Commit%20Activity&style=flat-square&logo=github)](https://github.com/AnalogFeelings/MilkShader/graphs/commit-activity)
[![Mastodon Follow](https://img.shields.io/mastodon/follow/109309123442839534?domain=https%3A%2F%2Ftech.lgbt%2F&style=flat-square&logo=mastodon&logoColor=white&label=Follow%20Me!&color=6364ff)](https://tech.lgbt/@analog_feelings)

> [!NOTE]
> This is an unofficial fork of [AnalogFeelings/MilkShader](https://github.com/AnalogFeelings/MilkShader) (archived), by Analog Feelings, under the MIT License. All credit for the original addon goes to them.
>
> Changes in this fork:
> - **Fixes "Failed to parse addon file":** newer Garry's Mod versions only allow `shaders/fxc/*.vcs`. The published addon also contained the ShaderCompile output folder (`shaders/shaders/fxc/`), which made the whole addon fail to load. `addon.json` now excludes it.
> - **`analogfeelings_milk_enabled` applies immediately** when changed from the console, instead of only on the next launch.

This is a custom post processing shader for Garry's Mod, that requires the March 2025 update.

Visuals inspired by **Milk inside a bag of milk inside a bag of milk**. Shader code based on https://github.com/LucaSinUnaS/Milk-Filter.

## :inbox_tray: Install
1. Download **milkshader.zip** from the [latest release](https://github.com/IttsMichael/MilkShader/releases/latest). It includes the compiled shader, so nothing needs to be built.
2. If you are subscribed to the [original Workshop item](https://steamcommunity.com/sharedfiles/filedetails/?id=3452733745), unsubscribe from it, so the broken copy doesn't load as well.
3. Extract the zip into **garrysmod** > **addons** in your Garry's Mod install, so you end up with `addons/milkshader/lua/...`.
4. In game, turn the shader on with `analogfeelings_milk_enabled 1` in the console, or with **Spawn menu** > **Options** > **Milk Shader** > **Enable Shader**. Use `analogfeelings_milk_enabled 0` to turn it off. The setting is saved between sessions.

Addons installed as a folder work normally but don't appear in the in-game Addons menu, which only lists Workshop addons.

The release also has **milk_shader.gma**, the packed addon, for uploading to the Workshop.

## :package: Building
1. Grab a copy of [ShaderCompile](https://github.com/SCell555/ShaderCompile/releases/latest), and place it in the root of the repository.
2. Open cmd or PowerShell in the repository root and execute `./ShaderCompile.exe /O 3 -ver 20b -shaderpath ./shaders milk_ps20b.hlsl`.
3. Once done, go to **shaders** > **shaders** > **fxc** and copy **milk_ps20b.vcs**.
4. Paste the file in **shaders** > **fxc**.
5. Go to where your Garry's Mod install is, then go to **garrysmod** > **addons**, create a subfolder (e.g. **milkshader**), and copy these into it: **lua**, **materials**, and **shaders/fxc/milk_ps20b.vcs** (keeping the same folder structure). The source files (`.hlsl`) and the **shaders/shaders** folder are not needed.

To pack a `.gma` instead, run `gmad.exe create -folder <repository> -out milk_shader.gma` (gmad is in **GarrysMod** > **bin**). `addon.json` already excludes the source files and the **shaders/shaders** folder.

# :balance_scale: License
Licensed under the MIT License. You can read it [here](LICENSE.txt).

> [!WARNING]  
> THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
