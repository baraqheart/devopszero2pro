

***

## 🔒 HTTP, TLS & Certificates

### **HTTP Request/Response Flow**

**HTTP (Hypertext Transfer Protocol)** is an application-layer protocol for transmitting hypermedia documents, such as HTML. It follows a client-server model and is **stateless**.

1.  **Connection:** The client (e.g., a browser) opens a TCP connection to the server's IP address on the specified port (usually 80 for HTTP, 443 for HTTPS).
2.  **Request:** The client sends an **HTTP Request** message to the server, including the **method** (GET, POST, etc.), the requested resource URL, and header fields.
3.  **Processing:** The server receives the request, processes it (e.g., retrieves data from a database), and prepares a response.
4.  **Response:** The server sends an **HTTP Response** message back to the client, including a **Status Code**, header fields, and the requested data (body).
5.  **Closure:** The connection is often closed, especially if the `Connection: close` header is used. With HTTP/1.1 and later, connections can be kept alive (`Connection: keep-alive`) for subsequent requests.

---

### **HTTP Methods**

These methods define the desired action to be performed on the identified resource.

| Method | Description | Idempotent? | Safe? | Typical Use |
| :---: | :--- | :---: | :---: | :--- |
| **GET** | Retrieves data from the server. | Yes | Yes | Loading a webpage or fetching data. |
| **POST** | Submits data to be processed (e.g., uploading a file, submitting a form). | No | No | Creating a new resource. |
| **PUT** | Replaces all current representations of the target resource with the request payload. | Yes | No | Updating an existing resource entirely. |
| **DELETE** | Removes the specified resource. | Yes | No | Deleting a record. |
| **HEAD** | Asks for a response identical to a GET request, but **without the response body**. | Yes | Yes | Checking if a resource exists or checking metadata (headers) before downloading. |

* **Idempotent:** Making the same request multiple times will have the same effect as making it once (though the response status may differ).
* **Safe:** The method does not alter the state of the server (only GET and HEAD are safe).

---

### **HTTP Status Codes**

Three-digit codes returned by the server indicating the outcome of the request.

| Range | Name | Meaning | Common Examples |
| :---: | :--- | :--- | :--- |
| **1xx** | Informational | Request received, continuing process. | 100 (Continue) |
| **2xx** | Success | The action was successfully received, understood, and accepted. | **200 (OK)**, 201 (Created), 204 (No Content) |
| **3xx** | Redirection | Further action needs to be taken to complete the request. | **301 (Moved Permanently)**, 302 (Found) |
| **4xx** | Client Error | The request contains bad syntax or cannot be fulfilled. | **400 (Bad Request)**, **401 (Unauthorized)**, **403 (Forbidden)**, **404 (Not Found)** |
| **5xx** | Server Error | The server failed to fulfill an apparently valid request. | **500 (Internal Server Error)**, 502 (Bad Gateway), **503 (Service Unavailable)** |

---

### **HTTPS/TLS**

**HTTPS (Hypertext Transfer Protocol Secure)** is HTTP layered on top of **TLS (Transport Layer Security)**, ensuring secure, encrypted communication.

* **TLS Handshake:** A cryptographic negotiation process that establishes the secure session *before* HTTP data is exchanged. 
    1.  **Client Hello:** Client sends supported TLS versions, cipher suites, and a random number.
    2.  **Server Hello:** Server chooses the best mutually supported TLS version and cipher suite and sends its **public certificate** and a random number.
    3.  **Authentication:** Client validates the certificate and uses the server's public key to securely exchange a pre-master secret.
    4.  **Key Exchange:** Both client and server use the exchanged secrets and random numbers to generate the final **symmetric session key**.
    5.  **Secured Data:** All subsequent application data (HTTP) is encrypted using this session key.


---

### **Certificates**

A digital certificate is a small data file that cryptographically binds an organization's public key to its details.

* **CA (Certificate Authority):** A trusted third-party organization (e.g., DigiCert, Let's Encrypt) that issues and signs digital certificates. Trust in the CA is what validates the identity of the certificate holder.
* **Intermediate CA:** CAs often use intermediate certificates to sign end-entity certificates. This protects the highly sensitive **Root CA** key.
* **Self-Signed Certificate:** A certificate signed by the entity that created it, rather than a trusted external CA. Browsers and operating systems will show a security warning because they don't inherently trust the issuer.
    * *Use Case:* Internal services, development environments, or VPNs where internal trust can be explicitly configured.

---

### **Revocation Methods**

If a private key is compromised or a certificate is improperly issued, it must be revoked before its expiration date.

* **CRL (Certificate Revocation List):** A list, digitally signed by the CA, of all certificates that have been revoked. Clients must periodically download this (potentially large) list and check it locally.
* **OCSP (Online Certificate Status Protocol):** A more efficient, real-time method. The client sends a query to the CA's OCSP responder about the status of a specific certificate. The CA returns a simple, small, signed response: "Good," "Revoked," or "Unknown." This reduces overhead compared to downloading the entire CRL.

***

