# Post API - /add_post - Animated List template example

`body.json`:
```
{
  "template": "content-list",
  "title": "Animated list example",
  "body": "Item 1\nItem 2\nItem 3",
  "content_zones": [15]
}
```

Request:
```
http --follow POST https://dive-networks.com/api/rpc/34/add_post \
Authorization:"Token your-api-token-here" \
< body.json
```

Response:
```
HTTP/1.1 201 Created
(...headers...)

{
    "result": {
        "background_color": "ffffff", 
        "body": "Item 1\nItem 2\nItem 3", 
        "content_zones": [
            15
        ], 
        "duration": null, 
        "frequency": 300, 
        "fullscreen_playback": false, 
        "id": 13371, 
        "iframe_url": null, 
        "image_height": null, 
        "image_layout": "auto", 
        "image_url": null, 
        "image_width": null, 
        "intro_background_color": "6d4fc3", 
        "intro_text_color": "ffffff", 
        "is_published": true, 
        "media_type": null, 
        "override_end": null, 
        "override_start": null, 
        "pdf_height": null, 
        "pdf_numpages": null, 
        "pdf_thumbnail_url": null, 
        "pdf_url": null, 
        "pdf_width": null, 
        "priority": "low", 
        "schedule_end": "2019-07-03T07:39:50.858642-04:00", 
        "schedule_start": "2019-06-26T07:39:50.858597-04:00", 
        "show_data_source_in_player": true, 
        "show_post_in_player_window": true, 
        "show_publication_time": false, 
        "show_text_in_ticker": false, 
        "show_title_in_player": true, 
        "subtitle": null, 
        "template": "content-list", 
        "text_color": "000000", 
        "text_layout": "auto", 
        "title": "Animated list example", 
        "uploaded_file_s3_bucket": "", 
        "uploaded_file_s3_key": "", 
        "uploaded_file_size_bytes": null, 
        "video_filename": null, 
        "video_url": null, 
        "youtube_url": null
    }
}
```
