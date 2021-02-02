## 1. Users
| Column | Type | Details |
|--------|------|---------|
|id      |serial|PK       |
|username|string(50)|not null, unique|
|email|string(255)|not null, unique|
|password|string|not null|
|hashedPassword|binary|not null|
|createdAt|date_time|not null|
|updatedAt|date_time|not null|
- `Users` hasMany `Habits`
- `Users` hasMany `Followers`
- `Users` hasMany `Likes`
- `Users` hasMany `Comments`
- `Users` belongsToMany `Habits` through `FollowHabits`

## 2. Habits
| Column | Type | Details |
|--------|------|---------|
|id      |serial|PK       |
|userId| integer|FK `Users`|
|name|string(50)| not null|
|repeatDaily|boolean| not null, default false|
|repeatWeekly|boolean| not null, default false|
|repeatMonthly|boolean| not null, default false|
|repeatNone|boolean|not null, default true|
|goalTimes|int| nullable|
|goalPer|string| nullable|
|startDate|date|not null|
|public|boolean|not null, default false|
|completed|boolean|default false|
|dateCompleted|date|nullable|
|createdAt|date_time|not null|
|updatedAt|date_time|not null|
- `Habits` belongsTo `Users`
- `Habits` hasMany `DiaryEntries`
- `Habits` hasMany `Likes`
- `Habits` hasMany `Comments`
- `Habits` belongsToMany `Users` through `FollowHabits`

## 3. DiaryEntries
| Column | Type | Details |
|--------|------|---------|
|id      |serial|PK       |
|habitId|integer|FK `Habits`, not null|
|entry|text|not null|
|public|boolean|not null, default false|
|createdAt|date_time|not null|
|updatedAt|date_time|not null|
- `DiaryEntries` belongsTo `Habits`
- `DiaryEntries` hasMany `Likes`
- `DiaryEntries` hasMany `Comments`

## 4. Followers
| Column | Type | Details |
|--------|------|---------|
|id      |serial|PK       |
|userId|integer|FK `Users`, not null|
|followerId|integer|FK `Users`, not null|
|createdAt|date_time|not null|
|updatedAt|date_time|not null|
- `Followers` belongsTo `Users`

## 5. Likes
| Column | Type | Details |
|--------|------|---------|
|id      |serial|PK       |
|userId|integer|FK `Users`, not null|
|diaryEntryId|integer|FK `DiaryEntries`, nullable|
|habitId|integer|FK `Habits`, nullable|
|createdAt|date_time|not null|
|updatedAt|date_time|not null|
- `Likes` belongsTo `Users`
- `Likes` belongsTo `DiaryEntries`
- `Likes` belongsTo `Habits`

## 6. Comments
| Column | Type | Details |
|--------|------|---------|
|id      |serial|PK       |
|userId| integer|FK `Users`, not null|
|habitId| integer|FK `Habits`, nullable|
|diaryEntryId| integer|FK `DiaryEntries`, nullable|
|comment| text|not null|
|createdAt|date_time|not null|
|updatedAt|date_time|not null|
- `Comments` belongsTo `Habits`
- `Comments` belongsTo `DiaryEntries`
- `Comments` belongsTo `Users`

## 7. FollowHabits
| Column | Type | Details |
|--------|------|---------|
|id      |serial|PK       |
|userId| integer|FK `Users`, not null|
|habitId| integer|FK `Habits`, not null|
|createdAt|date_time|not null|
|updatedAt|date_time|not null|
- Join table between `Users` and `Habits`