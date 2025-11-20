```markdown
# 🎓 Horizon English School - Official Website

![School Banner](images/hero-bg.jpg)

**Journey from Cradle to Career**

Official website for Horizon English School, Gondia - A premier CBSE-affiliated primary school in Maharashtra, India.

## 🌟 Features

- Responsive design for all devices
- Modern UI with smooth animations
- Admission inquiry forms
- Photo gallery
- Principal & Director messages
- Contact information for both branches

## 🚀 Quick Start

### Local Development
```bash
# Simply open in browser
open index.html
```

### Docker Deployment
```bash
# Build the image
docker build -t horizon-school .

# Run the container
docker run -d -p 8080:80 horizon-school

# Or use docker-compose
docker-compose up -d
```

Access at: http://localhost:8080

## 📁 Project Structure

```
horizon-school/
├── index.html          # Main website file
├── images/             # School photos
├── Dockerfile          # Docker configuration
├── docker-compose.yml  # Docker Compose setup
└── nginx.conf          # Nginx configuration
```

## 🏗️ CI/CD Pipeline

Automated deployment using GitHub Actions:
- ✅ Automatic builds on push to main
- ✅ Docker image creation
- ✅ Deploy to GitHub Pages
- ✅ Deploy to Vercel/Netlify

## 📞 Contact

- **Address**: Mama Chowk & Cholud Road, Gondia, Maharashtra - 441601
- **Phone**: +91-XXXXXXXXXX
- **Email**: info@horizonschool.edu.in

## 📄 License

© 2025 Horizon English School, Gondia. All Rights Reserved.
```

---