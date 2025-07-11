# Telegram API Forwarder for Cloudflare Workers

This project provides a Cloudflare Worker that acts as a forwarder for the Telegram API.  It's designed to bypass potential network restrictions or limitations that might exist in certain regions. By deploying this worker, you can proxy requests to the official Telegram API (`api.telegram.org`), allowing your application to interact with the Telegram service.

## Features

*   **Bypasses Restrictions:**  Designed to circumvent network limitations.
*   **Simple Deployment:** Easily deployable to Cloudflare Workers.
*   **Preserves Request Data:**  Forwards the original request method, headers, and body to the Telegram API.
*   **Error Handling:** Includes basic error handling and logging for debugging.
*   **Handles Redirects:** Follows redirects from the Telegram API.

## Getting Started

### Prerequisites

*   A Cloudflare account.
*   A Cloudflare Worker enabled.
*   Basic knowledge of JavaScript and Cloudflare Workers.

### Deployment

1.  **Clone or Create a New Project:** If you haven't already, clone the repository (or create a new one for your project). If you're starting from scratch, create a directory for your project.
2.  **Create the `index.js` File:**  Create a file named `index.js` in the root of your project directory.
3.  **Paste the Code:** Copy the following JavaScript code into your `index.js` file:

    ```javascript
    /**
     *  Telegram API Forwarder for Cloudflare Workers
     *  @author Max Base
     *  @version 1.0
     */
    addEventListener('fetch', event => {
      event.respondWith(handleRequest(event.request));
    });
    
    /**
     * Handles incoming requests, forwards them to the Telegram API,
     * and returns the API's response.
     *
     * @param {Request} request - The incoming fetch request.
     * @returns {Promise<Response>} The response from the Telegram API, or an error response.
     */
    async function handleRequest(request) {
      try {
        const url = new URL(request.url);
    
        url.hostname = 'api.telegram.org';
    
        const newRequest = new Request(url.toString(), {
          method: request.method,
          headers: request.headers,
          body: request.body,
          redirect: 'follow'
        });
    
        const response = await fetch(newRequest);
        return response;
      } catch (error) {
        console.error('Error forwarding request:', error);
        return new Response('Telegram API Forwarder Error', {
          status: 500,
          headers: {
            'content-type': 'text/plain; charset=utf-8',
          },
        });
      }
    }
    ```

4.  **Deploy to Cloudflare Workers:**
    *   Log in to your Cloudflare account.
    *   Go to the "Workers & Pages" section.
    *   Click "Create Application" and select "Worker."
    *   In the editor, either:
        *   Paste the code directly into the editor, or
        *   Upload your `index.js` file.
    *   Give your worker a name (e.g., `telegram-forwarder`).
    *   Click "Save and Deploy."

5.  **Testing:**
    *   After deployment, Cloudflare will provide a URL for your worker (e.g., `telegram-forwarder.yourdomain.workers.dev`).
    *   Use `curl` or a tool like Postman to test your worker:
        ```bash
        curl https://your-worker-name.your-subdomain.workers.dev/bot<YOUR_BOT_TOKEN>/getMe
        ```
        Replace `<YOUR_BOT_TOKEN>` with your actual Telegram bot token.
    *   Verify that you receive a successful response from the Telegram API.

6.  **Configure a Custom Domain (Recommended):** For a production environment, configure a custom domain or subdomain in Cloudflare and point it to your worker.

## Configuration

*   **`index.js`:** This file contains the main logic for the worker. You generally don't need to change this unless you want to add advanced features.
*   **Telegram Bot Token:**  You'll use your bot token in your application's requests to your worker's URL. For example:  `https://your-worker-name.your-subdomain.workers.dev/bot<YOUR_BOT_TOKEN>/sendMessage`.
*   **Cloudflare Dashboard:** You can manage your worker through the Cloudflare dashboard, including viewing logs and setting up a custom domain.

## Troubleshooting

*   **"Telegram API Forwarder Error":** Check the Cloudflare Worker logs (in the dashboard) for more detailed error messages. This usually indicates a problem with the request to the Telegram API.
*   **Network Errors:** Ensure that there are no firewalls or network restrictions blocking outgoing connections from the Cloudflare Worker.
*   **Incorrect Bot Token:** Double-check that your bot token is correct.
*   **CORS Issues:** If you're making requests from a web browser, ensure that CORS (Cross-Origin Resource Sharing) is correctly configured, or your browser may block the requests. However, this is usually handled automatically by Cloudflare Workers.

## Security Considerations

*   **HTTPS:** Always use HTTPS for all connections to your worker.
*   **Bot Token Exposure:**  Be careful not to expose your bot token in your client-side code. Store it securely (e.g., in environment variables).

## Future Enhancements

*   **Rate Limiting:** Implement rate limiting to prevent abuse.
*   **Advanced Logging:** Add more detailed logging to the worker.
*   **Authentication:** Add authentication to restrict access to the worker.
*   **Request/Response Transformation:** Allow for modifying the requests and/or responses.
*   **Support for Webhooks:** Implement support for Telegram webhooks, so your bot can receive updates.

## License

This project is licensed under the [MIT License](LICENSE.md) - see the `LICENSE.md` file for details.

Copyright 2025, Max Base
