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
  - Path: `/v1/maliciousfile`
  - Parameters: `date`
  - Response Format
  - Example Request and Response
##Request
```
curl -X GET \
  'https://cloudintel.himanshuanand.com/v1/maliciousip?date=2023-11-28' \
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

For obtaining API free keys please reach out to [email](me@himanshuanand.com)

---


## Contributing

### Contributing to AWSAttacks

Nothing for now.

---

## Contact and Support

### Contact and Support

Contact [email](me@himanshuanand.com) for support and queries related to the AWSAttacks project or open a [issue](https://github.com/unknownhad/AWSAttacks/issues)

---
