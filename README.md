# ComfyUI Safetensors Inspector - Web Version

A simple HTML page that analyzes ComfyUI JSON workflow files to find all .safetensors files and generates Google search links for them.

## Features

- **📁 File Upload**: Drag and drop or click to upload ComfyUI JSON files
- **🔍 Smart Detection**: Automatically detects and categorizes different types of safetensors files:
  - Checkpoints
  - LoRA models
  - VAE models
  - ControlNet models
  - Upscalers
  - Embeddings
- **🌐 Google Search Links**: Generates Google search links for each safetensors file
- **🎛️ Toggle Control**: Option to limit Google searches to Hugging Face only
- **📱 Responsive**: Works on desktop and mobile devices

## Usage

1. **Open the HTML file**: Double-click `index.html` to open it in your web browser
2. **Upload JSON**: Drag and drop your ComfyUI workflow JSON file or click "Choose JSON File"
3. **View Results**: See all found safetensors files with their types and search links
4. **Toggle Search**: Check "Limit Google to Hugging Face" to search only Hugging Face
5. **Click Links**: Click any Google search link to find the model

## How It Works

The page uses JavaScript to:
1. Parse the uploaded JSON file
2. Recursively search for any string containing ".safetensors"
3. Determine the model type based on filename, key names, and context
4. Generate Google search links (with optional Hugging Face filter)
5. Display results in a clean table format

## Benefits Over Desktop App

✅ **No Installation**: Just open the HTML file in any browser  
✅ **Cross-Platform**: Works on Windows, Mac, Linux, mobile  
✅ **No Dependencies**: Pure HTML/CSS/JavaScript, no Python required  
✅ **Easy Sharing**: Can be hosted on any web server  
✅ **Always Updated**: No need to update the application  

## File Structure

```
├── index.html          # Main HTML file with all functionality
├── README_HTML.md      # This documentation
└── comfyui_inspector.py # Original Python version (for reference)
```

## Browser Compatibility

- Chrome/Chromium (recommended)
- Firefox
- Safari
- Edge
- Mobile browsers

## Security Note

All processing happens locally in your browser. No data is sent to external servers. The JSON file is only processed on your device.
