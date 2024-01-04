# Welcome to the AWSAttacks Wiki!

Welcome to the AWSAttacks Wiki! This resource is designed to guide you through the usage of the AWSAttacks API, a tool for fetching information about malicious IPs and files. Here, you will find comprehensive documentation to help you get started, understand the API's functionalities, and integrate it into your systems.

## Table of Contents
- [Getting Started](#getting-started)
- [API Reference](#api-reference)
  - [Endpoint: Malicious IPs](#endpoint-malicious-ips)
  - [Endpoint: Malicious Files](#endpoint-malicious-files)
- [Authentication](#authentication)
- [Error Handling](#error-handling)
- [Contributing](#contributing)
- [Contact and Support](#contact-and-support)

---

## Getting Started

### Getting Started with AWSAttacks

This section provides an overview of how to set up and make your first request to the AWSAttacks API. Detailed instructions on installation, configuration, and basic usage will be covered.

#### Subsections:
- Installation
- Configuration
- Making Your First Request

---

## API Reference

### API Reference

This section details the available endpoints of the AWSAttacks API, including the required parameters, request format, and response structure.

#### Subsections:
- **Endpoint: Malicious IPs**
  - Path: `/v1/maliciousip`
  - Parameters: `date`
  - Response Format
  - Example Request and Response

- **Endpoint: Malicious Files**
  - This API is currently under dev
  - Path: `/v1/maliciousfile`
  - Parameters: `date`
  - Response Format
  - Example Request and Response

##Request
```
curl -X GET \
  'https://cloudintel.himanshuanand.com/v1/maliciousip?date=MM-DD-YYYY' \
  -H 'x-api-key: [Your_API_Key]' \
  -H 'x-email: [Your_Email]'
```
###Response:
Example response: 
```
[
    {
        "IP": "95.38.252.168",
        "connections": 43997
    },
    {
        "IP": "172.31.92.240",
        "connections": 31786
    }
...
]
```
---

## Authentication

### API Authentication

To obtain a free API key, please contact us at [me@himanshuanand.com](mailto:me@himanshuanand.com) OR fill this [form here](https://forms.gle/Eo163CxUssNE1S7z7). API keys are necessary for accessing the AWSAttacks API and ensure secure usage.


---


## Contributing

### Contributing to AWSAttacks

We welcome contributions to the AWSAttacks project. For guidelines on how to contribute, please refer to our [contribution guidelines](https://github.com/unknownhad/AWSAttacks/blob/main/CONTRIBUTING.md).

---

## Contact and Support

### Contact and Support

For support and queries related to the AWSAttacks project, please reach out to [me@himanshuanand.com](mailto:me@himanshuanand.com) or open an [issue](https://github.com/unknownhad/AWSAttacks/issues) on GitHub.

---
