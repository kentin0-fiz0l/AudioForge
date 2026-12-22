# AudioForge

## Quick commands

```bash
cd ~/Projects/Active/AudioForge
# Build SimpleGain plugin
cd plugins/SimpleGain
cmake -B build && cmake --build build
# Install to system plugin folder
cp -r build/SimpleGain_artefacts/VST3/SimpleGain.vst3 ~/Library/Audio/Plug-Ins/VST3/
```
