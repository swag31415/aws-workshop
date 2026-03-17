# calc-api.json

```json
[
    {
        "name": "add_numbers",
        "description": "Adds firstNumber and secondNumber together to get the sum (firstNumber + secondNumber)",
        "inputSchema": {
            "type": "object",
            "properties": {
                "firstNumber": {
                    "type": "number",
                    "description": "first number to add"
                },
                "secondNumber": {
                    "type": "number",
                    "description": "second number to add"
                }
            },
            "required": ["firstNumber", "secondNumber"]
        }
    },
    {
        "name": "subtract_numbers",
        "description": "Subtracts the subtrahend from the minuend to find the difference (minuend - subtrahend)",
        "inputSchema": {
            "type": "object",
            "properties": {
                "minuend": {
                    "type": "number",
                    "description": "the number to subtract from"
                },
                "subtrahend": {
                    "type": "number",
                    "description": "the number to subtract from the minuend"
                }
            },
            "required": ["minuend", "subtrahend"]
        }
    },
    {
        "name": "multiply_numbers",
        "description": "Multiplies multiplicand and multiplier together to get product (multiplicand * multiplier)",
        "inputSchema": {
            "type": "object",
            "properties": {
                "multiplicand": {
                    "type": "number",
                    "description": "the number to multiply"
                },
                "multiplier": {
                    "type": "number",
                    "description": "the number to multiply against the multiplicand"
                }
            },
            "required": ["multiplicand", "multiplier"]
        }
    },
    {
        "name": "divide_numbers",
        "description": "Divides the dividend by the divisor to find the quotient (dividend ÷ divisor)",
        "inputSchema": {
            "type": "object",
            "properties": {
                "dividend": {
                    "type": "number",
                    "description": "the number to divide into"
                },
                "divisor": {
                    "type": "number",
                    "description": "the number that dividend will be divided by"
                }
            },
            "required": ["dividend", "divisor"]
        }
    },

    {
        "name": "calculate_portfolio_return",
        "description": "Calculates the total return of a portfolio over a specified time period",
        "inputSchema": {
            "type": "object",
            "properties": {
                "portfolioId": {
                    "type": "string"
                },
                "startDate": {
                    "type": "string"
                },
                "endDate": {
                    "type": "string"
                },
                "includeIncome": {
                    "type": "boolean"
                }
            },
            "required": ["portfolioId", "startDate", "endDate"]
        }
    },
    {
        "name": "get_portfolio_positions",
        "description": "Retrieves all current positions in a specified portfolio",
        "inputSchema": {
            "type": "object",
            "properties": {
                "portfolioId": {
                    "type": "string"
                },
                "asOfDate": {
                    "type": "string"
                },
                "includeClosedPositions": {
                    "type": "boolean"
                }
            },
            "required": ["portfolioId"]
        }
    },
    {
        "name": "calculate_portfolio_volatility",
        "description": "Calculates historical volatility of a portfolio over a specified period",
        "inputSchema": {
            "type": "object",
            "properties": {
                "portfolioId": {
                    "type": "string"
                },
                "startDate": {
                    "type": "string"
                },
                "endDate": {
                    "type": "string"
                },
                "annualized": {
                    "type": "boolean"
                }
            },
            "required": ["portfolioId", "startDate", "endDate"]
        }
    },
    {
        "name": "calculate_portfolio_sharpe_ratio",
        "description": "Calculates the Sharpe ratio of a portfolio over a specified period",
        "inputSchema": {
            "type": "object",
            "properties": {
                "portfolioId": {
                    "type": "string"
                },
                "startDate": {
                    "type": "string"
                },
                "endDate": {
                    "type": "string"
                },
                "riskFreeRate": {
                    "type": "number"
                }
            },
            "required": ["portfolioId", "startDate", "endDate"]
        }
    },
    {
        "name": "get_portfolio_asset_allocation",
        "description": "Retrieves the asset allocation breakdown of a portfolio",
        "inputSchema": {
            "type": "object",
            "properties": {
                "portfolioId": {
                    "type": "string"
                },
                "asOfDate": {
                    "type": "string"
                },
                "allocationLevel": {
                    "type": "string"
                }
            },
            "required": ["portfolioId"]
        }
    },
    {
        "name": "rebalance_portfolio",
        "description": "Generates rebalancing trades to align a portfolio with its target allocation",
        "inputSchema": {
            "type": "object",
            "properties": {
                "portfolioId": {
                    "type": "string"
                },
                "targetAllocationId": {
                    "type": "string"
                },
                "rebalanceThreshold": {
                    "type": "number"
                },
                "cashBuffer": {
                    "type": "number"
                }
            },
            "required": ["portfolioId", "targetAllocationId"]
        }
    },
    {
        "name": "calculate_portfolio_drawdown",
        "description": "Calculates the maximum drawdown of a portfolio over a specified period",
        "inputSchema": {
            "type": "object",
            "properties": {
                "portfolioId": {
                    "type": "string"
                },
                "startDate": {
                    "type": "string"
                },
                "endDate": {
                    "type": "string"
                }
            },
            "required": ["portfolioId", "startDate", "endDate"]
        }
    },
    {
        "name": "get_portfolio_transaction_history",
        "description": "Retrieves transaction history for a portfolio within a date range",
        "inputSchema": {
            "type": "object",
            "properties": {
                "portfolioId": {
                    "type": "string"
                },
                "startDate": {
                    "type": "string"
                },
                "endDate": {
                    "type": "string"
                },
                "transactionTypes": {
                    "type": "array",
                    "items": {
                        "type": "string"
                    }
                }
            },
            "required": ["portfolioId", "startDate", "endDate"]
        }
    },
    {
        "name": "analyze_portfolio_liquidity",
        "description": "Analyzes the liquidity profile of a portfolio based on average trading volumes",
        "inputSchema": {
            "type": "object",
            "properties": {
                "portfolioId": {
                    "type": "string"
                },
                "asOfDate": {
                    "type": "string"
                },
                "liquidationThreshold": {
                    "type": "number"
                }
            },
            "required": ["portfolioId"]
        }
    },
    {
        "name": "calculate_portfolio_attribution",
        "description": "Performs performance attribution analysis on a portfolio for a specified period",
        "inputSchema": {
            "type": "object",
            "properties": {
                "portfolioId": {
                    "type": "string"
                },
                "benchmarkId": {
                    "type": "string"
                },
                "startDate": {
                    "type": "string"
                },
                "endDate": {
                    "type": "string"
                },
                "attributionLevel": {
                    "type": "string"
                }
            },
            "required": ["portfolioId", "benchmarkId", "startDate", "endDate"]
        }
    },

    {
        "name": "calculate_var",
        "description": "Calculates Value at Risk (VaR) for a portfolio or security",
        "inputSchema": {
            "type": "object",
            "properties": {
                "portfolioId": {
                    "type": "string"
                },
                "confidenceLevel": {
                    "type": "number"

... (truncated, 1941 total lines)
```
