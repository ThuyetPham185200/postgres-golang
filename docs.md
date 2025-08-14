CREATE TABLE rate_limiter_rules (
    id SERIAL PRIMARY KEY,
    action VARCHAR(50) NOT NULL,         -- tên hành động: post, like, comment, follow_unfollow, requests_per_ip...
    target_type VARCHAR(50) NOT NULL,    -- áp dụng cho: user, ip, global, post...
    limit_value INT NOT NULL,            -- số lượng tối đa
    time_unit VARCHAR(20) NOT NULL,      -- "second", "minute", "hour"
    description TEXT,                    -- mô tả rule
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
