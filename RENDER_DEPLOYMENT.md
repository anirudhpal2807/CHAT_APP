# 🚀 Render Deployment Guide

This guide will help you deploy your Chat App to Render.com

## 📋 Prerequisites

1. **GitHub Repository**: Your code should be pushed to GitHub
2. **MongoDB Atlas Account**: For database hosting
3. **Render Account**: Sign up at [render.com](https://render.com)

## 🔧 Step-by-Step Deployment

### 1. Prepare Your Repository

Make sure your repository contains:
- ✅ `package.json` with start script
- ✅ `server.js` as main file
- ✅ `render.yaml` (already included)
- ✅ `.gitignore` (already configured)
- ✅ `env.template` (environment variables template)

### 2. Set Up MongoDB Atlas

1. Go to [MongoDB Atlas](https://cloud.mongodb.com)
2. Create a new cluster (free tier available)
3. Create a database user
4. Whitelist all IP addresses (0.0.0.0/0) for Render
5. Get your connection string

### 3. Deploy to Render

#### Option A: Using render.yaml (Recommended)

1. **Connect Repository**:
   - Go to [Render Dashboard](https://dashboard.render.com)
   - Click "New +" → "Web Service"
   - Connect your GitHub repository
   - Select the repository and branch

2. **Configure Service**:
   - Render will automatically detect the `render.yaml` file
   - Review the configuration and click "Create Web Service"

3. **Set Environment Variables**:
   - Go to your service dashboard
   - Navigate to "Environment" tab
   - Add the following variables:
     ```
     MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/chatapp?retryWrites=true&w=majority
     JWT_SECRET=your-super-secret-jwt-key-here
     NODE_ENV=production
     ```

#### Option B: Manual Configuration

1. **Create Web Service**:
   - Name: `chatapp`
   - Environment: `Node`
   - Build Command: `npm install`
   - Start Command: `npm start`

2. **Environment Variables**:
   ```
   MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/chatapp?retryWrites=true&w=majority
   JWT_SECRET=your-super-secret-jwt-key-here
   NODE_ENV=production
   PORT=10000
   ```

### 4. Deploy and Test

1. **Deploy**: Click "Create Web Service" and wait for deployment
2. **Check Logs**: Monitor the deployment logs for any errors
3. **Test**: Visit your app URL (provided by Render)
4. **Register**: Create a test account to verify functionality

## 🔒 Security Notes

- **JWT_SECRET**: Use a strong, random secret key
- **MONGODB_URI**: Keep your database credentials secure
- **CORS**: Configure CORS_ORIGIN for production domains

## 📊 Monitoring

- **Logs**: Available in Render dashboard
- **Metrics**: Monitor CPU, memory, and response times
- **Health Checks**: Automatic health monitoring at `/`

## 🚨 Troubleshooting

### Common Issues:

1. **Build Fails**:
   - Check `package.json` has correct start script
   - Verify all dependencies are listed

2. **Database Connection**:
   - Ensure MongoDB Atlas IP whitelist includes 0.0.0.0/0
   - Check connection string format

3. **Environment Variables**:
   - Verify all required variables are set
   - Check for typos in variable names

4. **Port Issues**:
   - Render uses PORT environment variable
   - Don't hardcode port numbers

### Debug Commands:

```bash
# Check if app starts locally
npm start

# Test environment variables
node -e "console.log(process.env.MONGODB_URI)"

# Check package.json
cat package.json
```

## 🔄 Auto-Deploy

- **Enabled**: Changes to main branch auto-deploy
- **Manual**: Trigger deployment from Render dashboard
- **Rollback**: Available in deployment history

## 📈 Scaling

- **Free Tier**: 750 hours/month
- **Paid Plans**: Available for production use
- **Database**: MongoDB Atlas scales automatically

## 🎯 Production Checklist

- [ ] Environment variables configured
- [ ] Database connection working
- [ ] User registration/login tested
- [ ] Real-time messaging working
- [ ] File uploads working
- [ ] Mobile responsiveness tested
- [ ] SSL certificate active (automatic on Render)

## 📞 Support

- **Render Docs**: [render.com/docs](https://render.com/docs)
- **MongoDB Atlas**: [docs.atlas.mongodb.com](https://docs.atlas.mongodb.com)
- **Issues**: Check application logs in Render dashboard

---

**🎉 Congratulations!** Your Chat App should now be live on Render!
