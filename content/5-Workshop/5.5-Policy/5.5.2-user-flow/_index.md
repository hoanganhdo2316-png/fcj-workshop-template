---
title: "User-facing flow"
weight: 2
chapter: false
pre: " <b> 5.6.2. </b> "
---

### a. Zalo Login

In the target architecture, the user selects **Sign in with Zalo** on Macket and is redirected to Zalo to authorize access. Zalo redirects the user back to the Macket callback. The backend validates the response and creates a Macket session.

![Zalo Developers web login settings showing the Home URL and Callback URL fields](/images/5-Workshop/5.5-Policy/macket-zalo-developers-login.png)

**Configure Zalo Developers**

1. Open your app in **Zalo Developers**, select **Zalo Login → General settings** (`Đăng nhập bằng Zalo → Thiết lập chung`), and open the **Web** tab.
2. Set **Home URL** to your app’s homepage, for example `https://macket.io.vn`.
3. Set **Callback URL** to your app’s login callback, for example `https://macket.io.vn/login/zalo` as shown. Select **Add URL**, then **Save changes** (`Lưu thay đổi`). Use that exact saved URL as the `redirect_uri` when integrating login. [Zalo OAuth V4 documentation](https://docs.zaloplatforms.com/docs/Social/social-api/tham-khao/user-access-token-v4).

### b. FastAPI

1. **Load the listings.** The user opens Macket over HTTPS. Nginx on **Amazon EC2** serves the web interface and forwards `GET /api/products` to FastAPI. The interface sends `page` and `limit` to load one page of results at a time.
2. **Select eligible posts.** FastAPI reads the latest classification in **Amazon RDS for PostgreSQL**. The list includes individual sellers’ listings with at least one successfully extracted product that have not been hidden.
3. **Open details and images.** When the user opens a listing, the interface calls `GET /api/products/{post_id}`. FastAPI returns the listing details, original Facebook link, and presigned image URLs valid for 15 minutes. The browser uses those URLs to fetch images directly from **Amazon S3**.
4. **Find a listing and contact the seller.** The user filters by MacBook model, reviews the device details, and opens the original Facebook post to contact the seller.

#### Verify with a sample listing

Check `/api/health` over HTTPS. Run a limited collection and match one post with completed classification and extraction in **RDS** to the result from `/api/products`. Open the listing in the storefront and check that its image loads from **S3** and its link opens the correct Facebook post.

<!-- IMAGE 08: Sample listing on the storefront or its observed status. -->
