# Documentation: ThumbnailImages.tsx

## File Metadata
- **Path**: `autogpt_platform/frontend/src/components/contextual/PublishAgentModal/components/AgentInfoStep/components/ThumbnailImages.tsx`
- **Size**: 5344 bytes
- **Lines**: 156
- **Type**: .tsx
- **Last Modified**: 2025-11-15T12:52:23.724896

## Original Source

```tsx
"use client";

import * as React from "react";
import Image from "next/image";
import { IconCross, IconPlus } from "../../../../../__legacy__/ui/icons";
import { Button } from "@/components/atoms/Button/Button";
import { MagicWand } from "@phosphor-icons/react";
import { useThumbnailImages } from "./useThumbnailImages";
import { Text } from "@/components/atoms/Text/Text";

interface ThumbnailImagesProps {
  agentId: string | null;
  onImagesChange: (images: string[]) => void;
  initialImages?: string[];
  initialSelectedImage?: string | null;
  errorMessage?: string;
}

export function ThumbnailImages({
  agentId,
  onImagesChange,
  initialImages = [],
  initialSelectedImage = null,
  errorMessage,
}: ThumbnailImagesProps) {
  const {
    images,
    selectedImage,
    isGenerating,
    thumbnailsContainerRef,
    handleRemoveImage,
    handleAddImage,
    handleFileChange,
    handleGenerateImage,
    handleImageSelect,
  } = useThumbnailImages({
    agentId,
    onImagesChange,
    initialImages,
    initialSelectedImage,
  });

  return (
    <div className="space-y-2.5">
      <div className="flex flex-col items-start justify-start gap-1">
        <label className="text-sm font-medium leading-tight text-slate-950">
          Thumbnail images
        </label>
        <Text variant="body" className="!text-zinc-500">
          The first image will be used as the thumbnail for your agent.
        </Text>
        {errorMessage && <p className="text-sm text-red-500">{errorMessage}</p>}
      </div>
      <div className="relative flex aspect-video items-center justify-center overflow-hidden rounded-md border border-neutral-300 p-2.5">
        {selectedImage !== null && selectedImage !== undefined ? (
          <Image
            src={selectedImage}
            alt="Selected Thumbnail"
            fill
            style={{ objectFit: "cover" }}
            className="rounded-md object-cover"
          />
        ) : (
          <p className="font-sans text-sm font-normal text-neutral-600 dark:text-neutral-400">
            No images yet
          </p>
        )}
      </div>
      <div
        ref={thumbnailsContainerRef}
        className="flex items-center space-x-2 overflow-x-auto pb-6"
      >
        {images.length === 0 ? (
          <div className="flex w-full items-center justify-start gap-2 pl-2">
            <label
              htmlFor="image-upload"
              className="inline-flex h-[2.50rem] cursor-pointer items-center justify-center gap-1.5 whitespace-nowrap rounded-full border border-zinc-700 bg-transparent px-3 py-2 font-sans text-sm font-medium leading-snug text-black transition-colors hover:border-zinc-700 hover:bg-zinc-100 focus-visible:outline-none focus-visible:ring-1 focus-visible:ring-neutral-950 disabled:pointer-events-none disabled:opacity-50"
            >
              <input
                id="image-upload"
                type="file"
                accept="image/*"
                onChange={handleFileChange}
                className="hidden"
              />
              <IconPlus className="h-4 w-4" />
              <span>Add image</span>
            </label>
            <Button
              type="button"
              variant="outline"
              size="small"
              onClick={handleGenerateImage}
              disabled={isGenerating || images.length >= 5}
            >
              <MagicWand className="h-4 w-4" />
              {isGenerating
                ? "Generating..."
                : images.length >= 5
                  ? "Max images reached"
                  : "Generate"}
            </Button>
          </div>
        ) : (
          <>
            {images.map((src, index) => (
              <div
                key={index}
                className="relative flex-shrink-0 overflow-visible"
              >
                <Button
                  type="button"
                  size="small"
                  onClick={() => handleRemoveImage(index)}
                  className="absolute right-0 top-0 z-50 h-6 w-6 p-0"
                  aria-label="Remove image"
                >
                  <IconCross className="h-2 w-2 text-white" />
                </Button>
                <div
                  className={`relative aspect-video h-16 w-24 overflow-hidden rounded-md border-2 transition-colors ${
                    selectedImage === src
                      ? "border-blue-500 shadow-md"
                      : "border-transparent hover:border-gray-300"
                  }`}
                >
                  <Image
                    src={src}
                    alt={`Thumbnail ${index + 1}`}
                    fill
                    style={{ objectFit: "cover" }}
                    className="cursor-pointer"
                    onClick={() => handleImageSelect(src)}
                  />
                </div>
              </div>
            ))}
            {images.length < 5 ? (
              <Button
                type="button"
                onClick={handleAddImage}
                variant="outline"
                size="small"
                className="!ml-4"
              >
                <IconPlus className="h-4 w-4" />
                <span>Add image</span>
              </Button>
            ) : null}
          </>
        )}
      </div>
    </div>
  );
}

```



## Overview

TypeScript React component containing 156 lines of code.

## Detailed Analysis

- Import statements: 14

## Related Files

See folder index: [autogpt_platform/frontend/src/components/contextual/PublishAgentModal/components/AgentInfoStep/components/index.md](./index.md)

## Usage & Examples

This file is part of the AutoGPT project. Refer to the main repository documentation for usage examples.

## Performance & Security Notes

- File size: 5.22 KB
- Security: Review for sensitive data before deployment
- No automated security scan performed (manual review recommended)

## Testing

Refer to test files in the same directory or `tests/` folder if available.

---
*Generated by World's Best Repo Book Generator*
*Timestamp: 2025-11-15T12:56:30.085610*
