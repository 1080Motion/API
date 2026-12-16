# 1080 Motion Public API

The 1080 Motion Public API gives your own programs access to training data recorded on 1080 machines. Use it to connect 1080 Motion to an athlete management system, or to analyze the data yourself.

**[Read the documentation](https://docs.1080motion.com/docs/data-and-integrations/public-api)**

## API versions

| Version | Address | Status |
| --- | --- | --- |
| [REST API v2](https://docs.1080motion.com/docs/data-and-integrations/public-api/rest-api-v2) | `https://publicapi.1080motion.com/v2/` | Beta, recommended for new integrations |
| [REST API v1](https://docs.1080motion.com/docs/data-and-integrations/public-api/rest-api-v1) | `https://publicapi.1080motion.com/v1/` | Supported, will be retired later |
| [gRPC API](https://docs.1080motion.com/docs/data-and-integrations/public-api/grpc-api) | `https://publicapi-grpc.1080motion.com/` | Legacy, for existing integrations only |

All versions use the same [API key](https://docs.1080motion.com/docs/data-and-integrations/public-api/api-keys).

You can try the REST API in your browser with the interactive reference for [v2](https://publicapi.1080motion.com/scalar/v2) or [v1](https://publicapi.1080motion.com/scalar/v1).

## In this repository

- [Samples](Samples): sample programs for REST API v1 in C#, Python, and R, and for the gRPC API in C#
- [Protos](Protos): the `.proto` files for the gRPC API

## Questions

Contact us at api@1080motion.com.
