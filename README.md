![HLD Diagram](HLD%20diagram.png)

# Part 1: Requirements (from the FR/NFR reading)

## Functional Requirements (FR)

1. **User Registration and Login:** Users can create an account, register, and log in to the system.
2. **Store Data:** The system stores user information in a database.
3. **Store Created Links:** The system stores all created short links in the database.
4. **Create Short Links:** Users can create short URLs from long URLs.
5. **Delete Short Links:** Users can delete their existing short links.
6. **Redirect Processing:** The system redirects users from a short URL to its original URL.
7. **Basic Analytics:** Users can view basic statistics about their short links.
8. **Modify Links:** Users can edit or update their existing links.
9. **Link Expiration:** Users can set an expiration date for their short links.

---

## Non-Functional Requirements (NFR)

1. **Data Security:** User data should be encrypted and protected from unauthorized access.
2. **Mobile Accessibility:** The system should be accessible through mobile devices.
3. **Availability:** The system should maintain 99.9% availability each month.
4. **Read/Write Separation:** The system should separate read operations from write operations.

---

## Mark which requirements you’d consider out of scope for v1 and justify why ?

### The following requirements will be out of scope for the first version (v1):

1. **Basic Analytics**
2. **Modify Links**
3. **Link Expiration**
4. **Mobile Accessibility**

I want to launch V1 with its core features so customers can start using it and trust it. I will keep these features out of scope for V1 and add them in future versions as part of a subscription-based business model. This will help us generate more business revenue over time.

I will focus on the web version first to reduce development time and effort. This will help us test the product and see if it is successful before supporting mobile devices in future versions.

---

# Part 2: Capacity Estimation

Assuming **100M new Urls/month** and **100:1 read-to-write ratio**

<p align="center">
  <img src="Capacity%20Estimation1.png" width="600">
</p>

<p align="center">
  <img src="Capacity%20Estimation2.png" width="600">
</p>

---

# Part 3: High Level Design (from the HLD reading)

| Component       | Function                                              |
| --------------- | ----------------------------------------------------- |
| Users           | Send requests                                         |
| CDN             | Stores and serves cacheable content close to the user |
| Load Balancer   | Distributes the load across servers                   |
| API Gateway     | Routing, authentication, rate limiting                |
| Backend Servers | Execute business logic                                |
| Database        | Stores data                                           |
| Redis           | Temporarily caches the most frequently used links     |

---

# Part 4: Key Decisions

### SQL or NoSQL for storage, and why?

I'd choose **NoSQL** because the data here is simple, there are no relationships, and it would be faster in this case.
