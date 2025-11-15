# Documentation: FlowRunsTimeline.tsx

## File Metadata
- **Path**: `autogpt_platform/frontend/src/app/(platform)/monitoring/components/FlowRunsTimeline.tsx`
- **Size**: 5237 bytes
- **Lines**: 185
- **Type**: .tsx
- **Last Modified**: 2025-11-15T12:52:23.624895

## Original Source

```tsx
import { GraphExecutionMeta, LibraryAgent } from "@/lib/autogpt-server-api";
import {
  ComposedChart,
  DefaultLegendContentProps,
  Legend,
  Line,
  ResponsiveContainer,
  Scatter,
  Tooltip,
  XAxis,
  YAxis,
} from "recharts";
import moment from "moment/moment";
import { Card } from "@/components/__legacy__/ui/card";
import { cn, hashString } from "@/lib/utils";
import React from "react";
import { FlowRunStatusBadge } from "@/app/(platform)/monitoring/components/FlowRunStatusBadge";

export const FlowRunsTimeline = ({
  flows,
  executions,
  dataMin,
  className,
}: {
  flows: LibraryAgent[];
  executions: GraphExecutionMeta[];
  dataMin: "dataMin" | number;
  className?: string;
}) => (
  /* TODO: make logarithmic? */
  <ResponsiveContainer width="100%" height={120} className={className}>
    <ComposedChart>
      <XAxis
        dataKey="time"
        type="number"
        domain={[
          typeof dataMin == "string"
            ? dataMin
            : dataMin < 0
              ? Date.now() + dataMin * 1000
              : dataMin,
          Date.now(),
        ]}
        allowDataOverflow={true}
        tickFormatter={(unixTime) => {
          const now = moment();
          const time = moment(unixTime);
          return now.diff(time, "hours") < 24
            ? time.format("HH:mm")
            : time.format("YYYY-MM-DD HH:mm");
        }}
        name="Time"
        scale="time"
      />
      <YAxis
        dataKey="_duration"
        name="Duration (s)"
        tickFormatter={(s) => (s > 90 ? `${Math.round(s / 60)}m` : `${s}s`)}
      />
      <Tooltip
        content={({ payload }) => {
          if (payload && payload.length) {
            const data: GraphExecutionMeta & {
              time: number;
              _duration: number;
            } = payload[0].payload;
            const flow = flows.find((f) => f.graph_id === data.graph_id);
            return (
              <Card className="p-2 text-xs leading-normal">
                <p>
                  <strong>Agent:</strong> {flow ? flow.name : "Unknown"}
                </p>
                <div>
                  <strong>Status:</strong>&nbsp;
                  <FlowRunStatusBadge
                    status={data.status}
                    className="px-1.5 py-0"
                  />
                </div>
                <p>
                  <strong>Started:</strong>{" "}
                  {moment(data.started_at).format("YYYY-MM-DD HH:mm:ss")}
                </p>
                {data.stats && (
                  <p>
                    <strong>Duration / run time:</strong>{" "}
                    {formatDuration(data.stats.duration)} /{" "}
                    {formatDuration(data.stats.node_exec_time)}
                  </p>
                )}
              </Card>
            );
          }
          return null;
        }}
      />
      {flows.map((flow) => (
        <Scatter
          key={flow.id}
          data={executions
            .filter((e) => e.graph_id == flow.graph_id)
            .map((e) => ({
              ...e,
              time:
                e.started_at.getTime() + (e.stats?.node_exec_time ?? 0) * 1000,
              _duration: e.stats?.node_exec_time ?? 0,
            }))}
          name={flow.name}
          fill={`hsl(${(hashString(flow.id) * 137.5) % 360}, 70%, 50%)`}
        />
      ))}
      {executions.map((execution) => (
        <Line
          key={execution.id}
          type="linear"
          dataKey="_duration"
          data={[
            {
              ...execution,
              time: execution.started_at.getTime(),
              _duration: 0,
            },
            {
              ...execution,
              time: execution.ended_at.getTime(),
              _duration: execution.stats?.node_exec_time ?? 0,
            },
          ]}
          stroke={`hsl(${(hashString(execution.graph_id) * 137.5) % 360}, 70%, 50%)`}
          strokeWidth={2}
          dot={false}
          legendType="none"
        />
      ))}
      <Legend
        content={<ScrollableLegend />}
        wrapperStyle={{
          bottom: 0,
          left: 0,
          right: 0,
          width: "100%",
          display: "flex",
          justifyContent: "center",
        }}
      />
    </ComposedChart>
  </ResponsiveContainer>
);

export default FlowRunsTimeline;

const ScrollableLegend: React.FC<
  DefaultLegendContentProps & { className?: string }
> = ({ payload, className }) => {
  return (
    <div
      className={cn(
        "space-x-3 overflow-x-auto whitespace-nowrap px-4 text-sm",
        className,
      )}
      style={{ scrollbarWidth: "none" }}
    >
      {payload?.map((entry, index) => {
        if (entry.type == "none") return;
        return (
          <span key={`item-${index}`} className="inline-flex items-center">
            <span
              className="mr-1 inline-block size-2.5 rounded-full"
              style={{ backgroundColor: entry.color }}
            />
            <span>{entry.value}</span>
          </span>
        );
      })}
    </div>
  );
};

function formatDuration(seconds: number): string {
  return (
    (seconds < 100 ? seconds.toPrecision(2) : Math.round(seconds)).toString() +
    "s"
  );
}

```



## Overview

/* TODO: make logarithmic? */

## Detailed Analysis

- Import statements: 14

## Related Files

See folder index: [autogpt_platform/frontend/src/app/(platform)/monitoring/components/index.md](./index.md)

## Usage & Examples

This file is part of the AutoGPT project. Refer to the main repository documentation for usage examples.

## Performance & Security Notes

- File size: 5.11 KB
- Security: Review for sensitive data before deployment
- No automated security scan performed (manual review recommended)

## Testing

Refer to test files in the same directory or `tests/` folder if available.

---
*Generated by World's Best Repo Book Generator*
*Timestamp: 2025-11-15T12:56:30.611047*
