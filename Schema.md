<img width="1294" alt="Screen Shot 2021-02-02 at 2 59 41 PM" src="https://user-images.githubusercontent.com/64875866/106674395-caede000-6578-11eb-900f-645e0907b4cc.png">


## 1. Users
| Column | Type | Details |
|--------|------|---------|
|id      |serial|PK       |
|username|string(30)|not null, unique|
|email|string(255)|not null, unique|
|password|string|not null|
|hashedPassword|binary|not null|
|createdAt|date_time|not null|
|updatedAt|date_time|not null|
- `Users` hasMany `Goals`
- `Users` hasMany `Followers`
- `Users` hasMany `Likes`
- `Users` hasMany `Comments`
- `Users` belongsToMany `Goals` through `FollowGoals`

## 2. Goals
| Column | Type | Details |
|--------|------|---------|
|id      |serial|PK       |
|userId| integer|FK `Users`, not null|
|name|string(50)| not null|
|goalType|string(30)| not null|
|goalTimes|int| nullable|
|goalPer|string| nullable|
|startDate|date|not null|
|public|boolean|not null, default true|
|completed|boolean|default false|
|dateCompleted|date|nullable|
|createdAt|date_time|not null|
|updatedAt|date_time|not null|
- `Goals` belongsTo `Users`
- `Goals` hasMany `DiaryEntries`
- `Goals` hasMany `Likes`
- `Goals` hasMany `Comments`
- `Goals` belongsToMany `Users` through `FollowGoals`

## 3. DiaryEntries
| Column | Type | Details |
|--------|------|---------|
|id      |serial|PK       |
|goalId|integer|FK `Goals`, not null|
|entry|text|not null|
|emotion|string(25)|nullable|
|public|boolean|not null, default true|
|createdAt|date_time|not null|
|updatedAt|date_time|not null|
- `DiaryEntries` belongsTo `Goals`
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
|goalId|integer|FK `Goals`, nullable|
|createdAt|date_time|not null|
|updatedAt|date_time|not null|
- `Likes` belongsTo `Users`
- `Likes` belongsTo `DiaryEntries`
- `Likes` belongsTo `Goals`

## 6. Comments
| Column | Type | Details |
|--------|------|---------|
|id      |serial|PK       |
|userId| integer|FK `Users`, not null|
|goalId| integer|FK `Goals`, nullable|
|diaryEntryId| integer|FK `DiaryEntries`, nullable|
|comment| text|not null|
|createdAt|date_time|not null|
|updatedAt|date_time|not null|
- `Comments` belongsTo `Goals`
- `Comments` belongsTo `DiaryEntries`
- `Comments` belongsTo `Users`

## 7. FollowGoals
| Column | Type | Details |
|--------|------|---------|
|id      |serial|PK       |
|userId| integer|FK `Users`, not null|
|goalId| integer|FK `Goals`, not null|
|createdAt|date_time|not null|
|updatedAt|date_time|not null|
- Join table between `Users` and `Goals`