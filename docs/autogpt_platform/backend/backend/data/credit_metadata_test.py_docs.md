# Documentation: credit_metadata_test.py

## File Metadata
- **Path**: `autogpt_platform/backend/backend/data/credit_metadata_test.py`
- **Size**: 4978 bytes
- **Lines**: 142
- **Type**: .py
- **Last Modified**: 2025-11-15T12:52:23.097888

## Original Source

```python
"""
Tests for credit system metadata handling to ensure JSON casting works correctly.

This test verifies that metadata parameters are properly serialized when passed
to raw SQL queries with JSONB columns.
"""

# type: ignore

from typing import Any

import pytest
from prisma.enums import CreditTransactionType
from prisma.models import CreditTransaction, UserBalance

from backend.data.credit import BetaUserCredit
from backend.data.user import DEFAULT_USER_ID
from backend.util.json import SafeJson


@pytest.fixture
async def setup_test_user():
    """Setup test user and cleanup after test."""
    user_id = DEFAULT_USER_ID

    # Cleanup before test
    await CreditTransaction.prisma().delete_many(where={"userId": user_id})
    await UserBalance.prisma().delete_many(where={"userId": user_id})

    yield user_id

    # Cleanup after test
    await CreditTransaction.prisma().delete_many(where={"userId": user_id})
    await UserBalance.prisma().delete_many(where={"userId": user_id})


@pytest.mark.asyncio(loop_scope="session")
async def test_metadata_json_serialization(setup_test_user):
    """Test that metadata is properly serialized for JSONB column in raw SQL."""
    user_id = setup_test_user
    credit_system = BetaUserCredit(1000)

    # Test with complex metadata that would fail if not properly serialized
    complex_metadata = SafeJson(
        {
            "graph_exec_id": "test-12345",
            "reason": "Testing metadata serialization",
            "nested_data": {
                "key1": "value1",
                "key2": ["array", "of", "values"],
                "key3": {"deeply": {"nested": "object"}},
            },
            "special_chars": "Testing 'quotes' and \"double quotes\" and unicode: 🚀",
        }
    )

    # This should work without throwing a JSONB casting error
    balance, tx_key = await credit_system._add_transaction(
        user_id=user_id,
        amount=500,  # $5 top-up
        transaction_type=CreditTransactionType.TOP_UP,
        metadata=complex_metadata,
        is_active=True,
    )

    # Verify the transaction was created successfully
    assert balance == 500

    # Verify the metadata was stored correctly in the database
    transaction = await CreditTransaction.prisma().find_first(
        where={"userId": user_id, "transactionKey": tx_key}
    )

    assert transaction is not None
    assert transaction.metadata is not None

    # Verify the metadata contains our complex data
    metadata_dict: dict[str, Any] = dict(transaction.metadata)  # type: ignore
    assert metadata_dict["graph_exec_id"] == "test-12345"
    assert metadata_dict["reason"] == "Testing metadata serialization"
    assert metadata_dict["nested_data"]["key1"] == "value1"
    assert metadata_dict["nested_data"]["key3"]["deeply"]["nested"] == "object"
    assert (
        metadata_dict["special_chars"]
        == "Testing 'quotes' and \"double quotes\" and unicode: 🚀"
    )


@pytest.mark.asyncio(loop_scope="session")
async def test_enable_transaction_metadata_serialization(setup_test_user):
    """Test that _enable_transaction also handles metadata JSON serialization correctly."""
    user_id = setup_test_user
    credit_system = BetaUserCredit(1000)

    # First create an inactive transaction
    balance, tx_key = await credit_system._add_transaction(
        user_id=user_id,
        amount=300,
        transaction_type=CreditTransactionType.TOP_UP,
        metadata=SafeJson({"initial": "inactive_transaction"}),
        is_active=False,  # Create as inactive
    )

    # Initial balance should be 0 because transaction is inactive
    assert balance == 0

    # Now enable the transaction with new metadata
    enable_metadata = SafeJson(
        {
            "payment_method": "stripe",
            "payment_intent": "pi_test_12345",
            "activation_reason": "Payment confirmed",
            "complex_data": {"array": [1, 2, 3], "boolean": True, "null_value": None},
        }
    )

    # This should work without JSONB casting errors
    final_balance = await credit_system._enable_transaction(
        transaction_key=tx_key,
        user_id=user_id,
        metadata=enable_metadata,
    )

    # Now balance should reflect the activated transaction
    assert final_balance == 300

    # Verify the metadata was updated correctly
    transaction = await CreditTransaction.prisma().find_first(
        where={"userId": user_id, "transactionKey": tx_key}
    )

    assert transaction is not None
    assert transaction.isActive is True

    # Verify the metadata was updated with enable_metadata
    metadata_dict: dict[str, Any] = dict(transaction.metadata)  # type: ignore
    assert metadata_dict["payment_method"] == "stripe"
    assert metadata_dict["payment_intent"] == "pi_test_12345"
    assert metadata_dict["complex_data"]["array"] == [1, 2, 3]
    assert metadata_dict["complex_data"]["boolean"] is True
    assert metadata_dict["complex_data"]["null_value"] is None

```



## Overview

"""
"""
# type: ignore
"""Setup test user and cleanup after test."""
# Cleanup before test
# Cleanup after test
"""Test that metadata is properly serialized for JSONB column in raw SQL."""
# Test with complex metadata that would fail if not properly serialized

## Detailed Analysis

- Functions defined: 3
- Import statements: 13

### Functions

- `setup_test_user`
- `test_metadata_json_serialization`
- `test_enable_transaction_metadata_serialization`

## Related Files

See folder index: [autogpt_platform/backend/backend/data/index.md](./index.md)

## Usage & Examples

This file is part of the AutoGPT project. Refer to the main repository documentation for usage examples.

## Performance & Security Notes

- File size: 4.86 KB
- Security: Review for sensitive data before deployment
- No automated security scan performed (manual review recommended)

## Testing

Refer to test files in the same directory or `tests/` folder if available.

---
*Generated by World's Best Repo Book Generator*
*Timestamp: 2025-11-15T12:56:32.516405*
