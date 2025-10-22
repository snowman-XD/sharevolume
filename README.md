# American Tower (AMT) Shares Outstanding Tracker

A single-page, responsive web application built with Tailwind CSS that fetches and displays the maximum and minimum common stock shares outstanding for a given SEC CIK, filtered for fiscal years after 2020.

## Features

-   **Dynamic Data Display**: Shows the entity name, maximum and minimum common stock shares outstanding, and their corresponding fiscal years.
-   **Interactive CIK Loading**: Supports loading data for different companies by simply modifying the URL with a CIK parameter (e.g., `index.html?CIK=0001018724`).
-   **SEC EDGAR API Integration**: Fetches financial data directly from the SEC's EDGAR API.
-   **Responsive Design**: Utilizes Tailwind CSS to ensure a visually appealing and adaptive layout across various device sizes.
-   **User-Agent Handling (Conceptual)**: Demonstrates how a proxy service (like AIPipe) would be used to set a descriptive `User-Agent` for SEC API requests, as recommended by the SEC.

## Setup and Usage

1.  **Save the file**: Save the provided `index.html` content as `index.html` in a folder.
2.  **Open in browser**: Open the `index.html` file in your preferred web browser.
3.  **View Default Data**: By default, the application will load data for American Tower (CIK `0001053507`).
4.  **Load Custom CIK**: To view data for a different company, append `?CIK=YOUR_CIK_NUMBER` to the URL in your browser's address bar and press Enter. For example:
    `file:///path/to/your/index.html?CIK=0001018724`

## Important Note on User-Agent

The SEC EDGAR API guidance requests that applications set a descriptive `User-Agent` header for all requests to ensure proper identification and equitable access. Standard client-side `fetch` operations in web browsers do not allow direct control over the `User-Agent` header for security reasons.

This application attempts to address this by demonstrating a conceptual integration with a proxy service (e.g., AIPipe) which can correctly forward the desired `User-Agent` to the SEC API. If the proxy fails or is not correctly configured, the application falls back to a direct `fetch`, which will lack the custom `User-Agent` and might be subject to SEC rate limiting or blocking. For production environments, a robust proxy solution or a backend service is highly recommended to manage API requests and `User-Agent` headers effectively.