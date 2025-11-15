# Documentation: APIKeysModals.tsx

## File Metadata
- **Path**: `autogpt_platform/frontend/src/app/(platform)/profile/(user)/api_keys/components/APIKeysModals/APIKeysModals.tsx`
- **Size**: 4570 bytes
- **Lines**: 134
- **Type**: .tsx
- **Last Modified**: 2025-11-15T12:52:23.631895

## Original Source

```tsx
"use client";
import {
  Dialog,
  DialogContent,
  DialogDescription,
  DialogFooter,
  DialogHeader,
  DialogTitle,
  DialogTrigger,
} from "@/components/__legacy__/ui/dialog";
import { LuCopy } from "react-icons/lu";
import { Label } from "@/components/__legacy__/ui/label";
import { Input } from "@/components/__legacy__/ui/input";
import { Checkbox } from "@/components/__legacy__/ui/checkbox";
import { Button } from "@/components/__legacy__/ui/button";

import { useAPIkeysModals } from "./useAPIkeysModals";
import { APIKeyPermission } from "@/app/api/__generated__/models/aPIKeyPermission";

export const APIKeysModals = () => {
  const {
    isCreating,
    handleCreateKey,
    handleCopyKey,
    setIsCreateOpen,
    setIsKeyDialogOpen,
    isCreateOpen,
    isKeyDialogOpen,
    keyState,
    setKeyState,
  } = useAPIkeysModals();

  return (
    <div className="mb-4 flex justify-end">
      <Dialog open={isCreateOpen} onOpenChange={setIsCreateOpen}>
        <DialogTrigger asChild>
          <Button>Create Key</Button>
        </DialogTrigger>
        <DialogContent>
          <DialogHeader>
            <DialogTitle>Create New API Key</DialogTitle>
            <DialogDescription>
              Create a new AutoGPT Platform API key
            </DialogDescription>
          </DialogHeader>
          <div className="grid gap-4 py-4">
            <div className="grid gap-2">
              <Label htmlFor="name">Name</Label>
              <Input
                id="name"
                value={keyState.newKeyName}
                onChange={(e) =>
                  setKeyState((prev) => ({
                    ...prev,
                    newKeyName: e.target.value,
                  }))
                }
                placeholder="My AutoGPT Platform API Key"
              />
            </div>
            <div className="grid gap-2">
              <Label htmlFor="description">Description (Optional)</Label>
              <Input
                id="description"
                value={keyState.newKeyDescription}
                onChange={(e) =>
                  setKeyState((prev) => ({
                    ...prev,
                    newKeyDescription: e.target.value,
                  }))
                }
                placeholder="Used for..."
              />
            </div>
            <div className="grid gap-2">
              <Label>Permissions</Label>
              {Object.values(APIKeyPermission).map((permission) => (
                <div className="flex items-center space-x-2" key={permission}>
                  <Checkbox
                    id={permission}
                    checked={keyState.selectedPermissions.includes(permission)}
                    onCheckedChange={(checked: boolean) => {
                      setKeyState((prev) => ({
                        ...prev,
                        selectedPermissions: checked
                          ? [...prev.selectedPermissions, permission]
                          : prev.selectedPermissions.filter(
                              (p) => p !== permission,
                            ),
                      }));
                    }}
                  />
                  <Label htmlFor={permission}>{permission}</Label>
                </div>
              ))}
            </div>
          </div>
          <DialogFooter>
            <Button variant="outline" onClick={() => setIsCreateOpen(false)}>
              Cancel
            </Button>
            <Button onClick={handleCreateKey} disabled={isCreating}>
              Create
            </Button>
          </DialogFooter>
        </DialogContent>
      </Dialog>

      <Dialog open={isKeyDialogOpen} onOpenChange={setIsKeyDialogOpen}>
        <DialogContent>
          <DialogHeader>
            <DialogTitle>AutoGPT Platform API Key Created</DialogTitle>
            <DialogDescription>
              Please copy your AutoGPT API key now. You won&apos;t be able to
              see it again!
            </DialogDescription>
          </DialogHeader>
          <div className="flex items-center space-x-2">
            <code className="flex-1 rounded-md bg-secondary p-2 text-sm">
              {keyState.newApiKey}
            </code>
            <Button size="icon" variant="outline" onClick={handleCopyKey}>
              <LuCopy className="h-4 w-4" />
            </Button>
          </div>
          <DialogFooter>
            <Button onClick={() => setIsKeyDialogOpen(false)}>Close</Button>
          </DialogFooter>
        </DialogContent>
      </Dialog>
    </div>
  );
};

```



## Overview

TypeScript React component containing 134 lines of code.

## Detailed Analysis

- Import statements: 16

## Related Files

See folder index: [autogpt_platform/frontend/src/app/(platform)/profile/(user)/api_keys/components/APIKeysModals/index.md](./index.md)

## Usage & Examples

This file is part of the AutoGPT project. Refer to the main repository documentation for usage examples.

## Performance & Security Notes

- File size: 4.46 KB
- Security: Review for sensitive data before deployment
- No automated security scan performed (manual review recommended)

## Testing

Refer to test files in the same directory or `tests/` folder if available.

---
*Generated by World's Best Repo Book Generator*
*Timestamp: 2025-11-15T12:56:30.454411*
