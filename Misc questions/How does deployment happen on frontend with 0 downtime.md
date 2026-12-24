
- Frontend zero-downtime is achieved using immutable builds, hashed assets, and atomic traffic switching via CDN or hosting platforms. Old users continue using cached assets while new users load the new version, preventing downtime or asset mismatch
- For static frontends, we deploy immutable builds to S3 and serve via CloudFront with cache-safe assets. For SSR, we use ALB with rolling deployments on ECS or EC2 to ensure zero downtime.

## Strategy 3: Blue-Green deployment (frontend version)

![https://media2.dev.to/dynamic/image/width%3D800%2Cheight%3D%2Cfit%3Dscale-down%2Cgravity%3Dauto%2Cformat%3Dauto/https%3A%2F%2Fdev-to-uploads.s3.amazonaws.com%2Fuploads%2Farticles%2Fl8r6v501zh161fs1cju6.png](https://media2.dev.to/dynamic/image/width%3D800%2Cheight%3D%2Cfit%3Dscale-down%2Cgravity%3Dauto%2Cformat%3Dauto/https%3A%2F%2Fdev-to-uploads.s3.amazonaws.com%2Fuploads%2Farticles%2Fl8r6v501zh161fs1cju6.png)

![https://dz2cdn1.dzone.com/storage/temp/10286821-blue-green-1.jpg](https://dz2cdn1.dzone.com/storage/temp/10286821-blue-green-1.jpg)

![https://substackcdn.com/image/fetch/%24s_%213QNJ%21%2Cf_auto%2Cq_auto%3Agood%2Cfl_progressive%3Asteep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fecf0fd13-d140-452e-9cb7-3372460d3e94_1134x720.png](https://substackcdn.com/image/fetch/%24s_%213QNJ%21%2Cf_auto%2Cq_auto%3Agood%2Cfl_progressive%3Asteep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fecf0fd13-d140-452e-9cb7-3372460d3e94_1134x720.png)

**How it works:**

- **Blue** = current version
    
- **Green** = new version
    

Steps:

1. Deploy new build to **Green**
    
2. Run smoke tests
    
3. Switch CDN / load balancer to Green
    
4. Blue stays as fallback
    

🟢 Used in:

- Large enterprises
    
- Custom infra
    
- High-risk releases



## Strategy 4: Rolling updates (when SSR exists)

For **Next.js SSR / Node servers**:

![https://octopus.com/devops/video/software-deployments/rolling-deployment.gif](https://octopus.com/devops/video/software-deployments/rolling-deployment.gif)

![https://cdn.prod.website-files.com/6171016af5f2c575401ac7a0/667bc30effd7bd92ebcd93a4_6645bea6cc736d8c99824a6a_ImageryEppo_1.png](https://cdn.prod.website-files.com/6171016af5f2c575401ac7a0/667bc30effd7bd92ebcd93a4_6645bea6cc736d8c99824a6a_ImageryEppo_1.png)

![https://miro.medium.com/v2/resize%3Afit%3A1400/1%2ALgQh-4fxXIIb-BIsN-H0OQ.gif](https://miro.medium.com/v2/resize%3Afit%3A1400/1%2ALgQh-4fxXIIb-BIsN-H0OQ.gif)

Flow:

1. Load balancer has N frontend servers
    
2. Take 1 server out of rotation
    
3. Deploy new code
    
4. Health check
    
5. Put back in rotation
    
6. Repeat

## Strategy 5: Platform-managed zero downtime (Vercel / Netlify)

If you deploy on **Vercel** or **Netlify**:

You automatically get:

- Immutable deployments
    
- Atomic traffic switch
    
- CDN cache handling
    
- Rollback with one click
    

**You push → platform handles everything**


### Recommended AWS stack

- **S3** → stores build files
    
- **CloudFront** → CDN
    
- **Route 53** → DNS (optional)



## AWS – Dynamic Frontend
### Step-by-step flow

1. **Traffic comes via ALB**
    
2. ALB routes to multiple frontend servers
    
3. Start deployment:
    
    - Take **Instance-1** out of ALB
        
    - Deploy new code
        
    - Health check passes
        
    - Put Instance-1 back
        
4. Repeat for all instances
    

🟢 Users never hit a down server  
🟢 Old + new versions coexist
