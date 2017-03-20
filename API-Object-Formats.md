A variable named "posts" is returned to client (user) when the home page requested. "posts" is a list of json which contains content data (not the actual content). Every post object in "posts" has contains an object called "apiObject" which is the actual source (YouTube, Twitter etc.) specific data retrieved. Here is the structure of a single post;

    {
       apiObject: {}, //This is filled with source specific data. See below.
       source: String, //YouTube, Twitter etc. 
       date: {type: Date, default: Date.now}, //Date added to WebFeed
       removed: {type: Boolean, default: false} //Is post removed?
    }

"apiObject" will have different structure depending on source. This page will be updated to have a list of examples for each different source as reference. Then post and its contents can be accessed via ejs notation `<%posts[count].apiObject.apiSpesificPart%>`    

# Twitter
    "apiObject": {
        "lang": "en",
        "possibly_sensitive": false,
        "retweeted": false,
        "favorited": false,
        "favorite_count": 1908,
        "retweet_count": 2978,
        "is_quote_status": false,
        "contributors": null,
        "place": null,
        "coordinates": null,
        "geo": null,
        "user": {
            "translator_type": "none",
            "notifications": false,
            "follow_request_sent": false,
            "following": false,
            "default_profile_image": false,
            "default_profile": false,
            "has_extended_profile": false,
            "profile_use_background_image": true,
            "profile_text_color": "5A5A5A",
            "profile_sidebar_fill_color": "FFFFFF",
            "profile_sidebar_border_color": "FFFFFF",
            "profile_link_color": "1F527B",
            "profile_banner_url": "https://pbs.twimg.com/profile_banners/5402612/1398336837",
            "profile_image_url_https": "https://pbs.twimg.com/profile_images/460740982498013184/wIPwMwru_normal.png",
            "profile_image_url": "http://pbs.twimg.com/profile_images/460740982498013184/wIPwMwru_normal.png",
            "profile_background_tile": false,
            "profile_background_image_url_https": "https://pbs.twimg.com/profile_background_images/459283928017149952/IMgcIyBE.jpeg",
            "profile_background_image_url": "http://pbs.twimg.com/profile_background_images/459283928017149952/IMgcIyBE.jpeg",
            "profile_background_color": "FFFFFF",
            "is_translation_enabled": true,
            "is_translator": false,
            "contributors_enabled": false,
            "lang": "en",
            "statuses_count": 31516,
            "verified": true,
            "geo_enabled": false,
            "time_zone": "London",
            "utc_offset": 0,
            "favourites_count": 0,
            "created_at": "Sun Apr 22 14:42:37 +0000 2007",
            "listed_count": 126783,
            "friends_count": 3,
            "followers_count": 30426553,
            "protected": false,
            "entities": {
                "description": {
                    "urls": []
                },
                "url": {
                    "urls": [
                        {
                            "indices": [
                                0,
                                22
                            ],
                            "display_url": "bbc.co.uk/news",
                            "expanded_url": "http://www.bbc.co.uk/news",
                            "url": "http://t.co/vBzl7LOaso"
                        }
                    ]
                }
            },
            "url": "http://t.co/vBzl7LOaso",
            "description": "Breaking news alerts and updates from the BBC. For news, features, analysis follow @BBCWorld (international) or @BBCNews (UK). Latest sport news @BBCSport.",
            "location": "London, UK",
            "screen_name": "BBCBreaking",
            "name": "BBC Breaking News",
            "id_str": "5402612",
            "id": 5402612
        },
        "in_reply_to_screen_name": null,
        "in_reply_to_user_id_str": null,
        "in_reply_to_user_id": null,
        "in_reply_to_status_id_str": null,
        "in_reply_to_status_id": null,
        "source": "<a href=\"http://www.socialflow.com\" rel=\"nofollow\">SocialFlow<\/a>",
        "metadata": {
            "iso_language_code": "en",
            "result_type": "popular"
        },
        "entities": {
            "urls": [
                {
                    "indices": [
                        103,
                        126
                    ],
                    "display_url": "bbc.in/2nrxICo",
                    "expanded_url": "http://bbc.in/2nrxICo",
                    "url": "https://t.co/dEgEoIylrJ"
                }
            ],
            "user_mentions": [],
            "symbols": [],
            "hashtags": []
        },
        "truncated": false,
        "text": "UK PM Theresa May is to trigger Article 50 on Wednesday 29 March, formally starting the Brexit process https://t.co/dEgEoIylrJ",
        "id_str": "843788114707599361",
        "id": 843788114707599360,
        "created_at": "Mon Mar 20 11:35:38 +0000 2017"
    }

# YouTube
    "apiObject": {
        "snippet": {
            "localized": {
                "description": "Donald Trump's federal budget plan proposes large funding cuts with largely negative consequences. John Oliver examines the troubling priorities of the new administration.\n\nConnect with Last Week Tonight online...\nSubscribe to the Last Week Tonight YouTube channel for more almost news as it almost happens: www.youtube.com/user/LastWeekTonight\n\nFind Last Week Tonight on Facebook like your mom would:\nhttp://Facebook.com/LastWeekTonight\n\nFollow us on Twitter for news about jokes and jokes about news:\nhttp://Twitter.com/LastWeekTonight\n\nVisit our official site for all that other stuff at once:\nhttp://www.hbo.com/lastweektonight",
                "title": "Federal Budget: Last Week Tonight with John Oliver (HBO)"
            },
            "liveBroadcastContent": "none",
            "categoryId": "24",
            "tags": [
                "last week tonight federal budget",
                "last week tonight budget",
                "john oliver federal budget"
            ],
            "channelTitle": "LastWeekTonight",
            "thumbnails": {
                "maxres": {
                    "height": 720,
                    "width": 1280,
                    "url": "https://i.ytimg.com/vi/ySTQk6updjQ/maxresdefault.jpg"
                },
                "standard": {
                    "height": 480,
                    "width": 640,
                    "url": "https://i.ytimg.com/vi/ySTQk6updjQ/sddefault.jpg"
                },
                "high": {
                    "height": 360,
                    "width": 480,
                    "url": "https://i.ytimg.com/vi/ySTQk6updjQ/hqdefault.jpg"
                },
                "medium": {
                    "height": 180,
                    "width": 320,
                    "url": "https://i.ytimg.com/vi/ySTQk6updjQ/mqdefault.jpg"
                },
                "default": {
                    "height": 90,
                    "width": 120,
                    "url": "https://i.ytimg.com/vi/ySTQk6updjQ/default.jpg"
                }
            },
            "description": "Donald Trump's federal budget plan proposes large funding cuts with largely negative consequences. John Oliver examines the troubling priorities of the new administration.\n\nConnect with Last Week Tonight online...\nSubscribe to the Last Week Tonight YouTube channel for more almost news as it almost happens: www.youtube.com/user/LastWeekTonight\n\nFind Last Week Tonight on Facebook like your mom would:\nhttp://Facebook.com/LastWeekTonight\n\nFollow us on Twitter for news about jokes and jokes about news:\nhttp://Twitter.com/LastWeekTonight\n\nVisit our official site for all that other stuff at once:\nhttp://www.hbo.com/lastweektonight",
            "title": "Federal Budget: Last Week Tonight with John Oliver (HBO)",
            "channelId": "UC3XTzVzaHQEd30rQbuvCtTQ",
            "publishedAt": "2017-03-20T06:30:00.000Z"
        },
        "id": "ySTQk6updjQ",
        "etag": "\"uQc-MPTsstrHkQcRXL3IWLmeNsM/uwfJB6Btri2HiMuyYGg7QxQRj5w\"",
        "kind": "youtube#video"
    }