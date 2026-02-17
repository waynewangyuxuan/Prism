```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "Project Evaluation Schema",
  "description": "用于评估开源项目各维度质量的模板",
  "type": "object",
  "properties": {
    "meta": {
      "type": "object",
      "properties": {
        "projectName": { "type": "string" },
        "repoUrl": { "type": "string" },
        "evaluatedAt": { "type": "string", "format": "date" },
        "evaluator": { "type": "string" },
        "techStack": {
          "type": "array",
          "items": { "type": "string" }
        },
        "projectType": {
          "type": "string",
          "enum": ["web-app", "api-service", "cli-tool", "library", "monorepo", "mobile-app"]
        }
      }
    },
    "dimensions": {
      "type": "object",
      "properties": {
        "infrastructure": {
          "type": "object",
          "properties": {
            "projectStructure": {
              "$ref": "#/definitions/dimensionEval"
            },
            "dependencyManagement": {
              "$ref": "#/definitions/dimensionEval"
            },
            "buildSystem": {
              "$ref": "#/definitions/dimensionEval"
            },
            "environmentConfig": {
              "$ref": "#/definitions/dimensionEval"
            }
          }
        },
        "conventions": {
          "type": "object",
          "properties": {
            "codeStyle": {
              "$ref": "#/definitions/dimensionEval"
            },
            "typeSystem": {
              "$ref": "#/definitions/dimensionEval"
            },
            "errorHandling": {
              "$ref": "#/definitions/dimensionEval"
            },
            "logging": {
              "$ref": "#/definitions/dimensionEval"
            }
          }
        },
        "architecture": {
          "type": "object",
          "properties": {
            "moduleBoundaries": {
              "$ref": "#/definitions/dimensionEval"
            },
            "apiDesign": {
              "$ref": "#/definitions/dimensionEval"
            },
            "dataModeling": {
              "$ref": "#/definitions/dimensionEval"
            },
            "stateManagement": {
              "$ref": "#/definitions/dimensionEval"
            }
          }
        },
        "reliability": {
          "type": "object",
          "properties": {
            "testingStrategy": {
              "$ref": "#/definitions/dimensionEval"
            },
            "inputValidation": {
              "$ref": "#/definitions/dimensionEval"
            },
            "faultTolerance": {
              "$ref": "#/definitions/dimensionEval"
            }
          }
        },
        "operations": {
          "type": "object",
          "properties": {
            "cicd": {
              "$ref": "#/definitions/dimensionEval"
            },
            "deployment": {
              "$ref": "#/definitions/dimensionEval"
            },
            "security": {
              "$ref": "#/definitions/dimensionEval"
            }
          }
        },
        "devExperience": {
          "type": "object",
          "properties": {
            "documentation": {
              "$ref": "#/definitions/dimensionEval"
            },
            "localDev": {
              "$ref": "#/definitions/dimensionEval"
            },
            "contributing": {
              "$ref": "#/definitions/dimensionEval"
            }
          }
        },
        "integration": {
          "type": "object",
          "properties": {
            "externalServices": {
              "$ref": "#/definitions/dimensionEval"
            },
            "databaseAccess": {
              "$ref": "#/definitions/dimensionEval"
            },
            "messageQueue": {
              "$ref": "#/definitions/dimensionEval"
            }
          }
        }
      }
    },
    "extractedPrompts": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "dimension": { "type": "string" },
          "name": { "type": "string" },
          "description": { "type": "string" },
          "sourceFiles": {
            "type": "array",
            "items": { "type": "string" }
          },
          "prompt": { "type": "string" },
          "tags": {
            "type": "array",
            "items": { "type": "string" }
          }
        }
      }
    },
    "summary": {
      "type": "object",
      "properties": {
        "overallScore": { "type": "number" },
        "topStrengths": {
          "type": "array",
          "items": { "type": "string" }
        },
        "notablePatterns": {
          "type": "array",
          "items": { "type": "string" }
        },
        "recommendations": { "type": "string" }
      }
    }
  },
  "definitions": {
    "dimensionEval": {
      "type": "object",
      "properties": {
        "score": {
          "type": "integer",
          "minimum": 1,
          "maximum": 5,
          "description": "1=差, 2=一般, 3=合格, 4=良好, 5=优秀"
        },
        "weight": {
          "type": "number",
          "minimum": 0,
          "maximum": 1,
          "description": "该维度的重要性权重"
        },
        "extractPriority": {
          "type": "string",
          "enum": ["high", "medium", "low", "skip"],
          "description": "是否值得提取 pattern"
        },
        "notes": {
          "type": "string",
          "description": "评估笔记"
        },
        "keyFiles": {
          "type": "array",
          "items": { "type": "string" },
          "description": "相关的关键文件路径"
        },
        "patterns": {
          "type": "array",
          "items": { "type": "string" },
          "description": "识别到的具体 pattern"
        }
      },
      "required": ["score"]
    }
  }
}
```