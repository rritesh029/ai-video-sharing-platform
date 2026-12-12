# Database Design

Baseline v0.2 — proposed; no implementation or tests executed.

| Table | Columns (logical) |
|---|---|
| users | id,email,username,password_hash,status,created_at |
| roles | id,name |
| user_roles | user_id,role_id |
| refresh_tokens | id,user_id,token_hash,expires_at,revoked_at |
| verification_tokens | id,user_id,token_hash,purpose,expires_at |
| channels | id,owner_id,handle,name,description,avatar_url |
| videos | id,channel_id,title,description,visibility,status,duration,published_at |
| video_assets | id,video_id,asset_type,resolution,bitrate,object_key |
| video_uploads | id,video_id,upload_id,status,expires_at |
| processing_jobs | id,video_id,status,attempts,error_message |
| categories | id,name |
| tags | id,name |
| video_tags | video_id,tag_id |
| comments | id,video_id,user_id,parent_id,content,created_at |
| video_reactions | user_id,video_id,reaction_type |
| comment_reactions | user_id,comment_id,reaction_type |
| subscriptions | subscriber_id,channel_id,created_at |
| playlists | id,user_id,name,visibility |
| playlist_items | id,playlist_id,video_id,position |
| watch_history | user_id,video_id,position_seconds,updated_at |
| video_statistics | video_id,views,likes,dislikes,watch_time |
| notifications | id,user_id,type,payload,read_at |
| reports | id,reporter_id,target_type,target_id,reason,status |
| moderation_actions | id,moderator_id,target_id,action,reason |
| payment_orders | id,user_id,amount,currency,status |
| payments | id,order_id,provider_reference,status |
| entitlements | user_id,video_id,expires_at |
| outbox_events | id,event_type,payload,status,created_at |
| audit_logs | id,actor_id,action,resource_id,created_at |

Proposed conventions: UUID identifiers, timestamptz UTC, bigint nonnegative counters, integer seconds, numeric or integer minor units for money with currency; JSONB payloads; text with validated lengths. PK id where present; composite PK for join/reaction/history tables; video_statistics PK video_id. FK references corresponding parent; comments parent must belong to same video. Unique normalized email, handle, username, provider reference, playlist position per playlist. Explicit deletion policy pending; avoid cascading financial/audit records. Indexes: videos(channel_id,published_at DESC), videos(visibility,status,published_at), GIN search; comments(video_id,created_at DESC), comments(parent_id,created_at); subscriptions(channel_id); history(user_id,updated_at DESC); notifications(user_id,read_at,created_at); outbox(status,created_at).

Transactions: registration uniqueness; reaction upsert; subscription insert/delete; publish only READY; payment webhook dedup + entitlement atomic; outbox atomic with business writes. Use optimistic version or row lock where competing updates occur. Analytics eventual consistency. Mongo collections watch_events, search_events, engagement_events, playback_sessions, recommendation_events; unique eventId, timestamp, userId, videoId, sessionId, eventType, metadata; retention pending. Redis keys video:{id}:metadata 10m, channel:{id}:profile 10m, feed:{userId} 5m, trending:global 5m, rate:{userId}:{api} 1m, viewdedup:{sessionId}:{videoId} 30m, token:revoked:{id} remaining lifetime. Cache invalidation on writes; never authorize from stale public cache. Exact DDL, retention and isolation choices pending.

## AI data extension
See [ML_DATA_DESIGN](ML_DATA_DESIGN.md) for versioned jobs, results, transcripts, embeddings, feedback and evaluation records.
