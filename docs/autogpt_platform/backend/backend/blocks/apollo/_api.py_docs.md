# Documentation: _api.py

## File Metadata
- **Path**: `autogpt_platform/backend/backend/blocks/apollo/_api.py`
- **Size**: 4794 bytes
- **Lines**: 132
- **Type**: .py
- **Last Modified**: 2025-11-15T12:52:23.002887

## Original Source

```python
import logging
from typing import List

from backend.blocks.apollo._auth import ApolloCredentials
from backend.blocks.apollo.models import (
    Contact,
    EnrichPersonRequest,
    Organization,
    SearchOrganizationsRequest,
    SearchOrganizationsResponse,
    SearchPeopleRequest,
    SearchPeopleResponse,
)
from backend.util.request import Requests

logger = logging.getLogger(name=__name__)


class ApolloClient:
    """Client for the Apollo API"""

    API_URL = "https://api.apollo.io/api/v1"

    def __init__(self, credentials: ApolloCredentials):
        self.credentials = credentials
        self.requests = Requests()

    def _get_headers(self) -> dict[str, str]:
        return {"x-api-key": self.credentials.api_key.get_secret_value()}

    async def search_people(self, query: SearchPeopleRequest) -> List[Contact]:
        """Search for people in Apollo"""
        response = await self.requests.post(
            f"{self.API_URL}/mixed_people/search",
            headers=self._get_headers(),
            json=query.model_dump(exclude={"max_results"}),
        )
        data = response.json()
        parsed_response = SearchPeopleResponse(**data)
        if parsed_response.pagination.total_entries == 0:
            return []

        people = parsed_response.people

        # handle pagination
        if (
            query.max_results is not None
            and query.max_results < parsed_response.pagination.total_entries
            and len(people) < query.max_results
        ):
            while (
                len(people) < query.max_results
                and query.page < parsed_response.pagination.total_pages
                and len(parsed_response.people) > 0
            ):
                query.page += 1
                response = await self.requests.post(
                    f"{self.API_URL}/mixed_people/search",
                    headers=self._get_headers(),
                    json=query.model_dump(exclude={"max_results"}),
                )
                data = response.json()
                parsed_response = SearchPeopleResponse(**data)
                people.extend(parsed_response.people[: query.max_results - len(people)])

        logger.info(f"Found {len(people)} people")
        return people[: query.max_results] if query.max_results else people

    async def search_organizations(
        self, query: SearchOrganizationsRequest
    ) -> List[Organization]:
        """Search for organizations in Apollo"""
        response = await self.requests.post(
            f"{self.API_URL}/mixed_companies/search",
            headers=self._get_headers(),
            json=query.model_dump(exclude={"max_results"}),
        )
        data = response.json()
        parsed_response = SearchOrganizationsResponse(**data)
        if parsed_response.pagination.total_entries == 0:
            return []

        organizations = parsed_response.organizations

        # handle pagination
        if (
            query.max_results is not None
            and query.max_results < parsed_response.pagination.total_entries
            and len(organizations) < query.max_results
        ):
            while (
                len(organizations) < query.max_results
                and query.page < parsed_response.pagination.total_pages
                and len(parsed_response.organizations) > 0
            ):
                query.page += 1
                response = await self.requests.post(
                    f"{self.API_URL}/mixed_companies/search",
                    headers=self._get_headers(),
                    json=query.model_dump(exclude={"max_results"}),
                )
                data = response.json()
                parsed_response = SearchOrganizationsResponse(**data)
                organizations.extend(
                    parsed_response.organizations[
                        : query.max_results - len(organizations)
                    ]
                )

        logger.info(f"Found {len(organizations)} organizations")
        return (
            organizations[: query.max_results] if query.max_results else organizations
        )

    async def enrich_person(self, query: EnrichPersonRequest) -> Contact:
        """Enrich a person's data including email & phone reveal"""
        response = await self.requests.post(
            f"{self.API_URL}/people/match",
            headers=self._get_headers(),
            json=query.model_dump(),
            params={
                "reveal_personal_emails": "true",
            },
        )
        data = response.json()
        if "person" not in data:
            raise ValueError(f"Person not found or enrichment failed: {data}")

        contact = Contact(**data["person"])
        contact.email = contact.email or "-"
        return contact

```



## Overview

"""Client for the Apollo API"""
"""Search for people in Apollo"""
# handle pagination

## Detailed Analysis

- Functions defined: 5
- Classes defined: 1
- Import statements: 9

### Classes

- `ApolloClient`

### Functions

- `__init__`
- `_get_headers`
- `search_people`
- `search_organizations`
- `enrich_person`

## Related Files

See folder index: [autogpt_platform/backend/backend/blocks/apollo/index.md](./index.md)

## Usage & Examples

This file is part of the AutoGPT project. Refer to the main repository documentation for usage examples.

## Performance & Security Notes

- File size: 4.68 KB
- Security: Review for sensitive data before deployment
- No automated security scan performed (manual review recommended)

## Testing

Refer to test files in the same directory or `tests/` folder if available.

---
*Generated by World's Best Repo Book Generator*
*Timestamp: 2025-11-15T12:56:32.272046*
