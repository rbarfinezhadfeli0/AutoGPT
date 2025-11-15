# Documentation: Turnstile.tsx

## File Metadata
- **Path**: `autogpt_platform/frontend/src/components/auth/Turnstile.tsx`
- **Size**: 4996 bytes
- **Lines**: 195
- **Type**: .tsx
- **Last Modified**: 2025-11-15T12:52:23.715896

## Original Source

```tsx
"use client";
import { cn } from "@/lib/utils";
import { environment } from "@/services/environment";
import { useEffect, useRef, useState } from "react";

export interface TurnstileProps {
  siteKey: string;
  onVerify: (token: string) => void;
  onExpire?: () => void;
  onError?: (error: Error) => void;
  action?: string;
  className?: string;
  id?: string;
  shouldRender?: boolean;
  setWidgetId?: (id: string | null) => void;
}

export function Turnstile({
  siteKey,
  onVerify,
  onExpire,
  onError,
  action,
  className,
  id = "cf-turnstile",
  shouldRender = true,
  setWidgetId,
}: TurnstileProps) {
  const containerRef = useRef<HTMLDivElement>(null);
  const widgetIdRef = useRef<string | null>(null);
  const [loaded, setLoaded] = useState(false);

  // Load the Turnstile script
  useEffect(() => {
    if (environment.isServerSide() || !shouldRender) return;

    // Skip if already loaded
    if (window.turnstile) {
      setLoaded(true);
      return;
    }

    const scriptSrc =
      "https://challenges.cloudflare.com/turnstile/v0/api.js?render=explicit";

    // If a script already exists, reuse it and attach listeners
    const existingScript = Array.from(document.scripts).find(
      (s) => s.src === scriptSrc,
    );

    if (existingScript) {
      if (window.turnstile) {
        setLoaded(true);
        return;
      }

      const handleLoad: EventListener = () => {
        setLoaded(true);
      };
      const handleError: EventListener = () => {
        onError?.(new Error("Failed to load Turnstile script"));
      };

      existingScript.addEventListener("load", handleLoad);
      existingScript.addEventListener("error", handleError);

      return () => {
        existingScript.removeEventListener("load", handleLoad);
        existingScript.removeEventListener("error", handleError);
      };
    }

    // Create a single script element if not present and keep it in the document
    const script = document.createElement("script");
    script.src = scriptSrc;
    script.async = true;
    script.defer = true;

    const handleLoad: EventListener = () => {
      setLoaded(true);
    };
    const handleError: EventListener = () => {
      onError?.(new Error("Failed to load Turnstile script"));
    };

    script.addEventListener("load", handleLoad);
    script.addEventListener("error", handleError);

    document.head.appendChild(script);

    return () => {
      script.removeEventListener("load", handleLoad);
      script.removeEventListener("error", handleError);
    };
  }, [onError, shouldRender]);

  // Initialize and render the widget when script is loaded
  useEffect(() => {
    if (!loaded || !containerRef.current || !window.turnstile || !shouldRender)
      return;

    // Reset any existing widget
    if (widgetIdRef.current && window.turnstile) {
      try {
        window.turnstile.reset(widgetIdRef.current);
      } catch (err) {
        console.warn("Failed to reset existing Turnstile widget:", err);
      }
    }

    // Render a new widget
    if (window.turnstile) {
      widgetIdRef.current = window.turnstile.render(containerRef.current, {
        sitekey: siteKey,
        callback: (token: string) => {
          onVerify(token);
        },
        "expired-callback": () => {
          onExpire?.();
        },
        "error-callback": () => {
          onError?.(new Error("Turnstile widget encountered an error"));
        },
        action,
      });

      // Notify the hook about the widget ID
      setWidgetId?.(widgetIdRef.current);
    }

    return () => {
      if (widgetIdRef.current && window.turnstile) {
        try {
          window.turnstile.remove(widgetIdRef.current);
        } catch (err) {
          console.warn("Failed to remove Turnstile widget:", err);
        }
        setWidgetId?.(null);
        widgetIdRef.current = null;
      }
    };
  }, [
    loaded,
    siteKey,
    onVerify,
    onExpire,
    onError,
    action,
    shouldRender,
    setWidgetId,
  ]);

  // Method to reset the widget manually
  useEffect(() => {
    if (loaded && widgetIdRef.current && window.turnstile && shouldRender) {
      window.turnstile.reset(widgetIdRef.current);
    }
  }, [loaded, shouldRender]);

  // If shouldRender is false, don't render anything
  if (!shouldRender) {
    return null;
  }

  return (
    <div
      id={id}
      ref={containerRef}
      className={cn("my-4 flex items-center justify-center", className)}
    />
  );
}

// Add TypeScript interface to Window to include turnstile property
declare global {
  interface Window {
    turnstile?: {
      render: (
        container: HTMLElement,
        options: {
          sitekey: string;
          callback: (token: string) => void;
          "expired-callback"?: () => void;
          "error-callback"?: () => void;
          action?: string;
        },
      ) => string;
      reset: (widgetId: string) => void;
      remove: (widgetId: string) => void;
    };
  }
}

export default Turnstile;

```



## Overview

// Load the Turnstile script
// Skip if already loaded
// If a script already exists, reuse it and attach listeners

## Detailed Analysis

- Import statements: 6

## Related Files

See folder index: [autogpt_platform/frontend/src/components/auth/index.md](./index.md)

## Usage & Examples

This file is part of the AutoGPT project. Refer to the main repository documentation for usage examples.

## Performance & Security Notes

- File size: 4.88 KB
- Security: Review for sensitive data before deployment
- No automated security scan performed (manual review recommended)

## Testing

Refer to test files in the same directory or `tests/` folder if available.

---
*Generated by World's Best Repo Book Generator*
*Timestamp: 2025-11-15T12:56:30.109902*
