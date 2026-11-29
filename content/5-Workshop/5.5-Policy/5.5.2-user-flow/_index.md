---
title: "User-facing flow"
weight: 2
chapter: false
pre: " <b> 5.6.2. </b> "
---

### a. Zalo Login

**Zalo OAuth** is the sign-in method in the target architecture. The user authorizes access on Zalo and the backend handles the callback. This workshop currently walks through checking the listing flow served by FastAPI.

### b. FastAPI

Nginx forwards `/api/` requests to FastAPI. The backend retrieves eligible products from **RDS** and returns presigned image URLs. Users can filter by model, view images, and open the original post.

Open the site over HTTPS and check `/api/health`. Start one bounded collection run and trace the sample through RDS, the AI results, the S3 image, and the storefront.

<!-- IMAGE 08: Sample listing on the storefront or its observed status. -->
