# Technical Exercise Output — OWASP Juice Shop



## 1. Repository & Application Details

**Application:** OWASP Juice Shop

**Forked Repository:** https://github.com/npratik-testacc/juice-shop

**Local Runtime:** Docker Desktop (bound to localhost only)



## 2. Steps Followed to Run the Application


1. **Forked the repository on GitHub:**

Navigated to `https://github.com/juice-shop/juice-shop` and clicked **Fork** to create a copy under my GitHub account.



2. **Cloned the forked repository to my machine:**

```bash
git clone https://github.com/npratik-testacc/juice-shop.git
cd juice-shop
git remote -v
```


3. **Built and ran the application using Docker Desktop:**
```bash
docker build -t my-juice-shop .
docker run --rm -p 127.0.0.1:3000:3000 --name juice-shop my-juice-shop
```


4. **Verified the running application:**
Opened `http://localhost:3000` in a browser and confirmed the OWASP Juice Shop storefront loaded successfully. Took a screenshot and saved it to `docs/images/homepage.png`.



## 3. Homepage Screenshot

![OWASP Juice Shop Homepage](docs/images/homepage.png)

