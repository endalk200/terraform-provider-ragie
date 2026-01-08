# List Webhook Endpoints

List all webhook endpoints sorted by created_at in descending order. Results are paginated with a max limit of 100. When more endpoints are available, a `cursor` will be provided. Use the `cursor` parameter to retrieve the subsequent page.

# OpenAPI definition

```json
{
  "openapi": "3.1.0",
  "info": {
    "title": "Ragie API",
    "version": "1.0.0"
  },
  "servers": [
    {
      "url": "https://api.ragie.ai"
    }
  ],
  "paths": {
    "/webhook_endpoints": {
      "get": {
        "tags": ["webhook_endpoints"],
        "summary": "List Webhook Endpoints",
        "description": "List all webhook endpoints sorted by created_at in descending order. Results are paginated with a max limit of 100. When more endpoints are available, a `cursor` will be provided. Use the `cursor` parameter to retrieve the subsequent page.",
        "operationId": "ListWebhookEndpoints",
        "security": [
          {
            "auth": []
          }
        ],
        "parameters": [
          {
            "name": "cursor",
            "in": "query",
            "required": false,
            "schema": {
              "anyOf": [
                {
                  "type": "string"
                },
                {
                  "type": "null"
                }
              ],
              "description": "An opaque cursor for pagination",
              "title": "Cursor"
            },
            "description": "An opaque cursor for pagination"
          },
          {
            "name": "page_size",
            "in": "query",
            "required": false,
            "schema": {
              "type": "integer",
              "maximum": 100,
              "minimum": 1,
              "description": "The number of items per page (must be greater than 0 and less than or equal to 100)",
              "default": 10,
              "title": "Page Size"
            },
            "description": "The number of items per page (must be greater than 0 and less than or equal to 100)"
          }
        ],
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {
                  "properties": {
                    "pagination": {
                      "properties": {
                        "next_cursor": {
                          "anyOf": [
                            {
                              "type": "string"
                            },
                            {
                              "type": "null"
                            }
                          ],
                          "title": "Next Cursor"
                        },
                        "total_count": {
                          "type": "integer",
                          "title": "Total Count"
                        }
                      },
                      "type": "object",
                      "required": ["total_count"],
                      "title": "Pagination",
                      "x-readme-ref-name": "Pagination"
                    },
                    "webhook_endpoints": {
                      "items": {
                        "properties": {
                          "id": {
                            "type": "string",
                            "format": "uuid",
                            "title": "Id"
                          },
                          "created_at": {
                            "type": "string",
                            "format": "date-time",
                            "title": "Created At"
                          },
                          "updated_at": {
                            "type": "string",
                            "format": "date-time",
                            "title": "Updated At"
                          },
                          "name": {
                            "type": "string",
                            "title": "Name"
                          },
                          "url": {
                            "type": "string",
                            "maxLength": 2083,
                            "minLength": 1,
                            "format": "uri",
                            "title": "Url"
                          },
                          "partition_pattern": {
                            "anyOf": [
                              {
                                "type": "string"
                              },
                              {
                                "type": "null"
                              }
                            ],
                            "title": "Partition Pattern"
                          },
                          "active": {
                            "type": "boolean",
                            "title": "Active"
                          },
                          "secret": {
                            "type": "string",
                            "title": "Secret"
                          }
                        },
                        "type": "object",
                        "required": [
                          "id",
                          "created_at",
                          "updated_at",
                          "name",
                          "url",
                          "partition_pattern",
                          "active",
                          "secret"
                        ],
                        "title": "WebhookEndpoint",
                        "x-readme-ref-name": "WebhookEndpoint"
                      },
                      "type": "array",
                      "title": "Webhook Endpoints"
                    }
                  },
                  "type": "object",
                  "required": ["pagination", "webhook_endpoints"],
                  "title": "WebhookEndpointList",
                  "x-readme-ref-name": "WebhookEndpointList"
                }
              }
            }
          },
          "401": {
            "content": {
              "application/json": {
                "schema": {
                  "properties": {
                    "detail": {
                      "type": "string",
                      "title": "Detail"
                    }
                  },
                  "type": "object",
                  "required": ["detail"],
                  "title": "ErrorMessage",
                  "x-readme-ref-name": "ErrorMessage"
                }
              }
            },
            "description": "Unauthorized"
          },
          "402": {
            "content": {
              "application/json": {
                "schema": {
                  "properties": {
                    "detail": {
                      "type": "string",
                      "title": "Detail"
                    }
                  },
                  "type": "object",
                  "required": ["detail"],
                  "title": "ErrorMessage",
                  "x-readme-ref-name": "ErrorMessage"
                }
              }
            },
            "description": "Payment Required"
          },
          "422": {
            "description": "Validation Error",
            "content": {
              "application/json": {
                "schema": {
                  "properties": {
                    "detail": {
                      "items": {
                        "properties": {
                          "loc": {
                            "items": {
                              "anyOf": [
                                {
                                  "type": "string"
                                },
                                {
                                  "type": "integer"
                                }
                              ]
                            },
                            "type": "array",
                            "title": "Location"
                          },
                          "msg": {
                            "type": "string",
                            "title": "Message"
                          },
                          "type": {
                            "type": "string",
                            "title": "Error Type"
                          }
                        },
                        "type": "object",
                        "required": ["loc", "msg", "type"],
                        "title": "ValidationError",
                        "x-readme-ref-name": "ValidationError"
                      },
                      "type": "array",
                      "title": "Detail"
                    }
                  },
                  "type": "object",
                  "title": "HTTPValidationError",
                  "x-readme-ref-name": "HTTPValidationError"
                }
              }
            }
          },
          "429": {
            "content": {
              "application/json": {
                "schema": {
                  "properties": {
                    "detail": {
                      "type": "string",
                      "title": "Detail"
                    }
                  },
                  "type": "object",
                  "required": ["detail"],
                  "title": "ErrorMessage",
                  "x-readme-ref-name": "ErrorMessage"
                }
              }
            },
            "description": "Too Many Requests"
          },
          "500": {
            "content": {
              "application/json": {
                "schema": {
                  "properties": {
                    "detail": {
                      "type": "string",
                      "title": "Detail"
                    }
                  },
                  "type": "object",
                  "required": ["detail"],
                  "title": "ErrorMessage",
                  "x-readme-ref-name": "ErrorMessage"
                }
              }
            },
            "description": "Internal Server Error"
          }
        },
        "x-speakeasy-name-override": "list",
        "x-speakeasy-pagination": {
          "type": "cursor",
          "inputs": [
            {
              "name": "cursor",
              "type": "cursor",
              "in": "parameters"
            }
          ],
          "outputs": {
            "nextCursor": "$.pagination.next_cursor"
          }
        }
      }
    }
  },
  "webhooks": {
    "event": {
      "post": {
        "summary": "Event",
        "description": "When events occur in Ragie such as a document being processed, we'll send this data to URLs that you can register in app. Learn more about webhooks in our docs: https://docs.ragie.ai/docs/webhooks.",
        "operationId": "eventevent_post",
        "requestBody": {
          "content": {
            "application/json": {
              "schema": {
                "anyOf": [
                  {
                    "properties": {
                      "nonce": {
                        "type": "string",
                        "title": "Nonce"
                      },
                      "type": {
                        "type": "string",
                        "const": "document_status_updated",
                        "title": "Type"
                      },
                      "payload": {
                        "properties": {
                          "document_id": {
                            "type": "string",
                            "title": "Document Id"
                          },
                          "status": {
                            "anyOf": [
                              {
                                "type": "string",
                                "const": "ready"
                              },
                              {
                                "type": "string",
                                "const": "failed"
                              },
                              {
                                "type": "string",
                                "const": "indexed"
                              },
                              {
                                "type": "string",
                                "const": "keyword_indexed"
                              }
                            ],
                            "title": "Status"
                          },
                          "partition": {
                            "type": "string",
                            "title": "Partition"
                          },
                          "metadata": {
                            "additionalProperties": true,
                            "type": "object",
                            "title": "Metadata"
                          },
                          "external_id": {
                            "anyOf": [
                              {
                                "type": "string"
                              },
                              {
                                "type": "null"
                              }
                            ],
                            "title": "External Id"
                          },
                          "name": {
                            "type": "string",
                            "title": "Name"
                          },
                          "connection_id": {
                            "anyOf": [
                              {
                                "type": "string"
                              },
                              {
                                "type": "null"
                              }
                            ],
                            "title": "Connection Id"
                          },
                          "sync_id": {
                            "anyOf": [
                              {
                                "type": "string"
                              },
                              {
                                "type": "null"
                              }
                            ],
                            "title": "Sync Id"
                          },
                          "error": {
                            "anyOf": [
                              {
                                "type": "string"
                              },
                              {
                                "type": "null"
                              }
                            ],
                            "title": "Error"
                          }
                        },
                        "type": "object",
                        "required": [
                          "document_id",
                          "status",
                          "partition",
                          "metadata",
                          "external_id",
                          "name",
                          "connection_id",
                          "sync_id",
                          "error"
                        ],
                        "title": "DocumentUpdateWebhookPayload",
                        "x-readme-ref-name": "DocumentUpdateWebhookPayload"
                      }
                    },
                    "type": "object",
                    "required": ["nonce", "type", "payload"],
                    "title": "DocumentUpdateWebhook",
                    "x-readme-ref-name": "DocumentUpdateWebhook"
                  },
                  {
                    "properties": {
                      "nonce": {
                        "type": "string",
                        "title": "Nonce"
                      },
                      "type": {
                        "type": "string",
                        "const": "document_deleted",
                        "title": "Type"
                      },
                      "payload": {
                        "properties": {
                          "document_id": {
                            "type": "string",
                            "title": "Document Id"
                          },
                          "partition": {
                            "type": "string",
                            "title": "Partition"
                          },
                          "metadata": {
                            "additionalProperties": true,
                            "type": "object",
                            "title": "Metadata"
                          },
                          "external_id": {
                            "anyOf": [
                              {
                                "type": "string"
                              },
                              {
                                "type": "null"
                              }
                            ],
                            "title": "External Id"
                          },
                          "name": {
                            "type": "string",
                            "title": "Name"
                          },
                          "connection_id": {
                            "anyOf": [
                              {
                                "type": "string"
                              },
                              {
                                "type": "null"
                              }
                            ],
                            "title": "Connection Id"
                          },
                          "sync_id": {
                            "anyOf": [
                              {
                                "type": "string"
                              },
                              {
                                "type": "null"
                              }
                            ],
                            "title": "Sync Id"
                          }
                        },
                        "type": "object",
                        "required": [
                          "document_id",
                          "partition",
                          "metadata",
                          "external_id",
                          "name",
                          "connection_id",
                          "sync_id"
                        ],
                        "title": "DocumentDeleteWebhookPayload",
                        "x-readme-ref-name": "DocumentDeleteWebhookPayload"
                      }
                    },
                    "type": "object",
                    "required": ["nonce", "type", "payload"],
                    "title": "DocumentDeleteWebhook",
                    "x-readme-ref-name": "DocumentDeleteWebhook"
                  },
                  {
                    "properties": {
                      "nonce": {
                        "type": "string",
                        "title": "Nonce"
                      },
                      "type": {
                        "type": "string",
                        "const": "entity_extracted",
                        "title": "Type"
                      },
                      "payload": {
                        "properties": {
                          "entity_id": {
                            "type": "string",
                            "title": "Entity Id"
                          },
                          "document_id": {
                            "type": "string",
                            "title": "Document Id"
                          },
                          "instruction_id": {
                            "type": "string",
                            "title": "Instruction Id"
                          },
                          "document_metadata": {
                            "additionalProperties": true,
                            "type": "object",
                            "title": "Document Metadata"
                          },
                          "document_external_id": {
                            "anyOf": [
                              {
                                "type": "string"
                              },
                              {
                                "type": "null"
                              }
                            ],
                            "title": "Document External Id"
                          },
                          "document_name": {
                            "type": "string",
                            "title": "Document Name"
                          },
                          "partition": {
                            "type": "string",
                            "title": "Partition"
                          },
                          "sync_id": {
                            "anyOf": [
                              {
                                "type": "string"
                              },
                              {
                                "type": "null"
                              }
                            ],
                            "title": "Sync Id"
                          },
                          "data": {
                            "additionalProperties": true,
                            "type": "object",
                            "title": "Data"
                          }
                        },
                        "type": "object",
                        "required": [
                          "entity_id",
                          "document_id",
                          "instruction_id",
                          "document_metadata",
                          "document_external_id",
                          "document_name",
                          "partition",
                          "sync_id",
                          "data"
                        ],
                        "title": "EntityExtractedWebhookPayload",
                        "x-readme-ref-name": "EntityExtractedWebhookPayload"
                      }
                    },
                    "type": "object",
                    "required": ["nonce", "type", "payload"],
                    "title": "EntityExtractedWebhook",
                    "x-readme-ref-name": "EntityExtractedWebhook"
                  },
                  {
                    "properties": {
                      "nonce": {
                        "type": "string",
                        "title": "Nonce"
                      },
                      "type": {
                        "type": "string",
                        "const": "connection_sync_started",
                        "title": "Type"
                      },
                      "payload": {
                        "properties": {
                          "connection_id": {
                            "type": "string",
                            "title": "Connection Id"
                          },
                          "sync_id": {
                            "type": "string",
                            "title": "Sync Id"
                          },
                          "partition": {
                            "type": "string",
                            "title": "Partition"
                          },
                          "connection_metadata": {
                            "additionalProperties": true,
                            "type": "object",
                            "title": "Connection Metadata"
                          },
                          "create_count": {
                            "type": "integer",
                            "title": "Create Count"
                          },
                          "update_content_count": {
                            "type": "integer",
                            "title": "Update Content Count"
                          },
                          "update_metadata_count": {
                            "type": "integer",
                            "title": "Update Metadata Count"
                          },
                          "delete_count": {
                            "type": "integer",
                            "title": "Delete Count"
                          }
                        },
                        "type": "object",
                        "required": [
                          "connection_id",
                          "sync_id",
                          "partition",
                          "connection_metadata",
                          "create_count",
                          "update_content_count",
                          "update_metadata_count",
                          "delete_count"
                        ],
                        "title": "ConnectionSyncStartedWebhookPayload",
                        "x-readme-ref-name": "ConnectionSyncStartedWebhookPayload"
                      }
                    },
                    "type": "object",
                    "required": ["nonce", "type", "payload"],
                    "title": "ConnectionSyncStartedWebhook",
                    "x-readme-ref-name": "ConnectionSyncStartedWebhook"
                  },
                  {
                    "properties": {
                      "nonce": {
                        "type": "string",
                        "title": "Nonce"
                      },
                      "type": {
                        "type": "string",
                        "const": "connection_sync_progress",
                        "title": "Type"
                      },
                      "payload": {
                        "properties": {
                          "connection_id": {
                            "type": "string",
                            "title": "Connection Id"
                          },
                          "sync_id": {
                            "type": "string",
                            "title": "Sync Id"
                          },
                          "partition": {
                            "type": "string",
                            "title": "Partition"
                          },
                          "connection_metadata": {
                            "additionalProperties": true,
                            "type": "object",
                            "title": "Connection Metadata"
                          },
                          "create_count": {
                            "type": "integer",
                            "title": "Create Count"
                          },
                          "created_count": {
                            "type": "integer",
                            "title": "Created Count"
                          },
                          "update_content_count": {
                            "type": "integer",
                            "title": "Update Content Count"
                          },
                          "updated_content_count": {
                            "type": "integer",
                            "title": "Updated Content Count"
                          },
                          "update_metadata_count": {
                            "type": "integer",
                            "title": "Update Metadata Count"
                          },
                          "updated_metadata_count": {
                            "type": "integer",
                            "title": "Updated Metadata Count"
                          },
                          "delete_count": {
                            "type": "integer",
                            "title": "Delete Count"
                          },
                          "deleted_count": {
                            "type": "integer",
                            "title": "Deleted Count"
                          },
                          "errored_count": {
                            "type": "integer",
                            "title": "Errored Count"
                          }
                        },
                        "type": "object",
                        "required": [
                          "connection_id",
                          "sync_id",
                          "partition",
                          "connection_metadata",
                          "create_count",
                          "created_count",
                          "update_content_count",
                          "updated_content_count",
                          "update_metadata_count",
                          "updated_metadata_count",
                          "delete_count",
                          "deleted_count",
                          "errored_count"
                        ],
                        "title": "ConnectionSyncProgressWebhookPayload",
                        "x-readme-ref-name": "ConnectionSyncProgressWebhookPayload"
                      }
                    },
                    "type": "object",
                    "required": ["nonce", "type", "payload"],
                    "title": "ConnectionSyncProgressWebhook",
                    "x-readme-ref-name": "ConnectionSyncProgressWebhook"
                  },
                  {
                    "properties": {
                      "nonce": {
                        "type": "string",
                        "title": "Nonce"
                      },
                      "type": {
                        "type": "string",
                        "const": "connection_sync_finished",
                        "title": "Type"
                      },
                      "payload": {
                        "properties": {
                          "connection_id": {
                            "type": "string",
                            "title": "Connection Id"
                          },
                          "sync_id": {
                            "type": "string",
                            "title": "Sync Id"
                          },
                          "partition": {
                            "type": "string",
                            "title": "Partition"
                          },
                          "connection_metadata": {
                            "additionalProperties": true,
                            "type": "object",
                            "title": "Connection Metadata"
                          }
                        },
                        "type": "object",
                        "required": [
                          "connection_id",
                          "sync_id",
                          "partition",
                          "connection_metadata"
                        ],
                        "title": "ConnectionSyncFinishedWebhookPayload",
                        "x-readme-ref-name": "ConnectionSyncFinishedWebhookPayload"
                      }
                    },
                    "type": "object",
                    "required": ["nonce", "type", "payload"],
                    "title": "ConnectionSyncFinishedWebhook",
                    "x-readme-ref-name": "ConnectionSyncFinishedWebhook"
                  },
                  {
                    "properties": {
                      "nonce": {
                        "type": "string",
                        "title": "Nonce"
                      },
                      "type": {
                        "type": "string",
                        "const": "connection_limit_exceeded",
                        "title": "Type"
                      },
                      "payload": {
                        "properties": {
                          "connection_id": {
                            "type": "string",
                            "title": "Connection Id"
                          },
                          "partition": {
                            "anyOf": [
                              {
                                "type": "string"
                              },
                              {
                                "type": "null"
                              }
                            ],
                            "title": "Partition"
                          },
                          "connection_metadata": {
                            "additionalProperties": true,
                            "type": "object",
                            "title": "Connection Metadata"
                          },
                          "limit_type": {
                            "type": "string",
                            "const": "page_limit",
                            "title": "Limit Type"
                          }
                        },
                        "type": "object",
                        "required": [
                          "connection_id",
                          "partition",
                          "connection_metadata",
                          "limit_type"
                        ],
                        "title": "ConnectionLimitExceededWebhookPayload",
                        "x-readme-ref-name": "ConnectionLimitExceededWebhookPayload"
                      }
                    },
                    "type": "object",
                    "required": ["nonce", "type", "payload"],
                    "title": "ConnectionLimitExceededWebhook",
                    "x-readme-ref-name": "ConnectionLimitExceededWebhook"
                  },
                  {
                    "properties": {
                      "nonce": {
                        "type": "string",
                        "title": "Nonce"
                      },
                      "type": {
                        "type": "string",
                        "const": "partition_limit_exceeded",
                        "title": "Type"
                      },
                      "payload": {
                        "properties": {
                          "partition": {
                            "type": "string",
                            "title": "Partition"
                          },
                          "limit_type": {
                            "type": "string",
                            "enum": [
                              "pages_processed_limit_monthly",
                              "pages_hosted_limit_monthly",
                              "pages_processed_limit_max",
                              "pages_hosted_limit_max",
                              "video_processed_limit_monthly",
                              "video_processed_limit_max",
                              "audio_processed_limit_monthly",
                              "audio_processed_limit_max",
                              "media_streamed_limit_monthly",
                              "media_streamed_limit_max",
                              "media_hosted_limit_monthly",
                              "media_hosted_limit_max"
                            ],
                            "title": "Limit Type"
                          }
                        },
                        "type": "object",
                        "required": ["partition", "limit_type"],
                        "title": "PartitionLimitExceededWebhookPayload",
                        "x-readme-ref-name": "PartitionLimitExceededWebhookPayload"
                      }
                    },
                    "type": "object",
                    "required": ["nonce", "type", "payload"],
                    "title": "PartitionLimitExceededWebhook",
                    "x-readme-ref-name": "PartitionLimitExceededWebhook"
                  },
                  {
                    "properties": {
                      "nonce": {
                        "type": "string",
                        "title": "Nonce"
                      },
                      "type": {
                        "type": "string",
                        "const": "partition_limit_reset",
                        "title": "Type"
                      },
                      "payload": {
                        "properties": {
                          "partition": {
                            "type": "string",
                            "title": "Partition"
                          }
                        },
                        "type": "object",
                        "required": ["partition"],
                        "title": "PartitionLimitResetWebhookPayload",
                        "x-readme-ref-name": "PartitionLimitResetWebhookPayload"
                      }
                    },
                    "type": "object",
                    "required": ["nonce", "type", "payload"],
                    "title": "PartitionLimitResetWebhook",
                    "x-readme-ref-name": "PartitionLimitResetWebhook"
                  }
                ],
                "title": "Body"
              }
            }
          },
          "required": true
        },
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {}
              }
            }
          },
          "422": {
            "description": "Validation Error",
            "content": {
              "application/json": {
                "schema": {
                  "properties": {
                    "detail": {
                      "items": {
                        "properties": {
                          "loc": {
                            "items": {
                              "anyOf": [
                                {
                                  "type": "string"
                                },
                                {
                                  "type": "integer"
                                }
                              ]
                            },
                            "type": "array",
                            "title": "Location"
                          },
                          "msg": {
                            "type": "string",
                            "title": "Message"
                          },
                          "type": {
                            "type": "string",
                            "title": "Error Type"
                          }
                        },
                        "type": "object",
                        "required": ["loc", "msg", "type"],
                        "title": "ValidationError",
                        "x-readme-ref-name": "ValidationError"
                      },
                      "type": "array",
                      "title": "Detail"
                    }
                  },
                  "type": "object",
                  "title": "HTTPValidationError",
                  "x-readme-ref-name": "HTTPValidationError"
                }
              }
            }
          }
        }
      }
    }
  },
  "components": {
    "securitySchemes": {
      "auth": {
        "type": "http",
        "scheme": "bearer"
      }
    }
  },
  "security": [
    {
      "auth": []
    }
  ]
}
```
