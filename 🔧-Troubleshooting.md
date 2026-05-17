# 👓 Blurry text in legacy apps

- Find app's executable location
- Right click:
<br>➤ *Properties*
<br>➤ *Compatibility*
<br>➤ *change High DPI settings*
- ✓ Override high DPI scaling behavior

# 📁 Missing icons in Explorer

- **Command Prompt** *(as administrator):*

```
cd %homepath%\AppData\Local\Microsoft\Windows\Explorer

# Kill Explorer
taskkill /f /im explorer.exe

# Delete cache
del iconcache*

# Revive Explorer
explorer.exe
```

### <p align="center"> 𓅰 𓅬 𓅭 𓅮 𓅯 </p>
