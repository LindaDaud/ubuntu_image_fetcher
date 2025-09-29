# Ubuntu Image Fetcher

> *"I am because we are." – Ubuntu philosophy*

The **Ubuntu Image Fetcher** is a mindful Python tool that connects to the wider web community, fetches images from shared resources, and organizes them for later sharing and appreciation.  

It is built with Ubuntu principles in mind:  
- **Community**: Connects with the global internet to fetch resources.  
- **Respect**: Handles errors gracefully without crashing.  
- **Sharing**: Saves and organizes fetched images in a dedicated folder.  
- **Practicality**: Provides a simple, real-world tool for downloading images.  

---

## ✨ Features
- Prompts the user for an image URL  
- Creates a `Fetched_Images/` directory if it does not exist  
- Downloads and saves images with the correct filename (or generates one if missing)  
- Checks HTTP headers to ensure the file is an image  
- Handles errors gracefully (network issues, invalid links, wrong content type)  

---

## 🛠 Requirements
- Python 3.7+  
- [requests](https://pypi.org/project/requests/) library  

Install `requests` if you don’t have it:
```bash
pip install requests
