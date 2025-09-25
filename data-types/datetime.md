# DateTime

DateTime provides robust, immutable date and time handling with time zone support.

## Core Concepts

- **Immutable**: All operations return new DateTime instances
- **Time Zone Aware**: Supports both UTC and zoned DateTime
- **Type Safety**: Prevents common date manipulation errors
- **Precision**: Handles millisecond precision

## Creating DateTime Instances

```typescript
import { DateTime } from "effect";

// From string
const utc = DateTime.unsafeMake("2024-01-01T10:00:00Z");
const safe = DateTime.make("2024-01-01T10:00:00Z"); // Returns Option

// From Date object
const fromDate = DateTime.unsafeMake(new Date());

// From milliseconds
const fromMillis = DateTime.unsafeMake(1704110400000);

// From object parts
const fromParts = DateTime.unsafeMake({
	year: 2024,
	month: 1,
	day: 1,
	hour: 10,
	minute: 0,
	second: 0,
});

// Current time (requires Clock service)
const now = yield * DateTime.now();
const unsafeNow = DateTime.unsafeNow();
```

## Time Zone Handling

```typescript
// Create with time zone
const zoned = DateTime.unsafeMakeZoned("2024-01-01T10:00:00", {
	timeZone: "America/New_York",
});

// Convert time zones
const utcTime = DateTime.unsafeMake("2024-01-01T15:00:00Z");
const nyTime = DateTime.setTimeZone(utcTime, "America/New_York");
const tokyoTime = DateTime.setTimeZone(utcTime, "Asia/Tokyo");

// Named time zones
const timeZones = ["UTC", "America/New_York", "Europe/London", "Asia/Tokyo", "Australia/Sydney"];

// Offset time zones
const offsetTime = DateTime.unsafeMake("2024-01-01T10:00:00+05:30");
```

## DateTime Operations

```typescript
const baseTime = DateTime.unsafeMake("2024-01-01T10:00:00Z");

// Add/subtract time
const later = DateTime.add(baseTime, Duration.hours(2)); // 12:00:00
const earlier = DateTime.subtract(baseTime, Duration.minutes(30)); // 09:30:00

// Start/end of periods
const startOfDay = DateTime.startOfDay(baseTime); // 00:00:00
const endOfDay = DateTime.endOfDay(baseTime); // 23:59:59.999
const startOfMonth = DateTime.startOfMonth(baseTime); // 2024-01-01T00:00:00
const endOfYear = DateTime.endOfYear(baseTime); // 2024-12-31T23:59:59.999

// Comparisons
const time1 = DateTime.unsafeMake("2024-01-01T10:00:00Z");
const time2 = DateTime.unsafeMake("2024-01-01T15:00:00Z");

DateTime.lessThan(time1, time2); // true
DateTime.greaterThan(time1, time2); // false
DateTime.equals(time1, time1); // true

// Distance between times
const diff = DateTime.distance(time1, time2); // Duration
```

## Formatting and Parsing

```typescript
const dateTime = DateTime.unsafeMake("2024-01-15T14:30:00Z");

// ISO strings
const iso = DateTime.toISOString(dateTime); // "2024-01-15T14:30:00.000Z"

// Format with Intl.DateTimeFormat
const formatted = DateTime.format(dateTime, {
	weekday: "long",
	year: "numeric",
	month: "long",
	day: "numeric",
	hour: "2-digit",
	minute: "2-digit",
});

// Custom format patterns
const custom = DateTime.formatCustom(dateTime, "YYYY-MM-DD HH:mm:ss");

// Extract components
const year = DateTime.getYear(dateTime); // 2024
const month = DateTime.getMonth(dateTime); // 1
const day = DateTime.getDay(dateTime); // 15
const hour = DateTime.getHour(dateTime); // 14
```

## Practical Examples

```typescript
// Business hours checker
const isBusinessHours = (dateTime: DateTime.DateTime) => {
	const hour = DateTime.getHour(dateTime);
	const day = DateTime.getDayOfWeek(dateTime);

	return day >= 1 && day <= 5 && hour >= 9 && hour < 17;
};

// Meeting scheduler
const scheduleMeeting = (
	startTime: DateTime.DateTime,
	durationMinutes: number,
	timeZone: string
) => {
	const localStart = DateTime.setTimeZone(startTime, timeZone);
	const localEnd = DateTime.add(localStart, Duration.minutes(durationMinutes));

	return {
		start: localStart,
		end: localEnd,
		duration: Duration.minutes(durationMinutes),
	};
};

// Age calculation
const calculateAge = (birthDate: DateTime.DateTime) => {
	const now = DateTime.unsafeNow();
	const diff = DateTime.distance(birthDate, now);
	return Math.floor(Duration.toMillis(diff) / (1000 * 60 * 60 * 24 * 365.25));
};
```
