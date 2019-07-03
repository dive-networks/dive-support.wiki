# Post API - /add_post - PDF template example

1. Add `MediaUploadRequest`:

    Request:
    ```
    http --follow POST https://dive-networks.com/api/rpc/34/add_media_upload_request \
    Authorization:"Token your-api-token-here" \
    media_type=pdf
    ```
    
    Response:
    ```
    HTTP/1.1 201 Created
    (...headers...)
    
    {
        "result": {
            "created_at": "2019-06-24T06:07:32.336676-04:00", 
            "data": {}, 
            "expires_at": "2019-06-24T06:17:31.869985-04:00", 
            "id": 8, 
            "media_type": "pdf", 
            "presigned_s3_post": {
                "fields": {
                    "key": "pdfs/890b50de-aefe-4dff-831d-5d0c4afa1c59", 
                    "policy": "eyJleHBpcmF0aW9uIjogIjIwMTktMDYtMjRUMTA6MTc6MzJaIiwgImNvbmRpdGlvbnMiOiBbWyJjb250ZW50LWxlbmd0aC1yYW5nZSIsIDAsIDIwOTcxNTIwXSwgeyJidWNrZXQiOiAiZGl2ZS1tZWRpYS11cGxvYWQtdGVzdC0yMjA0MjAxOSJ9LCB7ImtleSI6ICJwZGZzLzg5MGI1MGRlLWFlZmUtNGRmZi04MzFkLTVkMGM0YWZhMWM1OSJ9LCB7IngtYW16LWFsZ29yaXRobSI6ICJBV1M0LUhNQUMtU0hBMjU2In0sIHsieC1hbXotY3JlZGVudGlhbCI6ICJBS0lBWEw3RUFHRFFRR0VIV1FRSS8yMDE5MDYyNC9ldS1jZW50cmFsLTEvczMvYXdzNF9yZXF1ZXN0In0sIHsieC1hbXotZGF0ZSI6ICIyMDE5MDYyNFQxMDA3MzJaIn1dfQ==", 
                    "x-amz-algorithm": "AWS4-HMAC-SHA256", 
                    "x-amz-credential": "AKIAXL7EAGDQQGEHWQQI/20190624/eu-central-1/s3/aws4_request", 
                    "x-amz-date": "20190624T100732Z", 
                    "x-amz-signature": "df66bb15840e3178b51c8abc38f52647f18a2eb4b94c19cca3ebca95f1dc6f77"
                }, 
                "url": "https://dive-media-upload-test-22042019.s3.amazonaws.com/"
            }, 
            "status": "init", 
            "updated_at": "2019-06-24T06:07:32.336744-04:00"
        }
    }
    ```

2. Upload PDF (copy URL and form field values from the `MediaUploadRequest`):

    Request:
    ```
    http --follow --form POST https://dive-media-upload-test-22042019.s3.amazonaws.com/ \
    key="pdfs/890b50de-aefe-4dff-831d-5d0c4afa1c59" \
    policy="eyJleHBpcmF0aW9uIjogIjIwMTktMDYtMjRUMTA6MTc6MzJaIiwgImNvbmRpdGlvbnMiOiBbWyJjb250ZW50LWxlbmd0aC1yYW5nZSIsIDAsIDIwOTcxNTIwXSwgeyJidWNrZXQiOiAiZGl2ZS1tZWRpYS11cGxvYWQtdGVzdC0yMjA0MjAxOSJ9LCB7ImtleSI6ICJwZGZzLzg5MGI1MGRlLWFlZmUtNGRmZi04MzFkLTVkMGM0YWZhMWM1OSJ9LCB7IngtYW16LWFsZ29yaXRobSI6ICJBV1M0LUhNQUMtU0hBMjU2In0sIHsieC1hbXotY3JlZGVudGlhbCI6ICJBS0lBWEw3RUFHRFFRR0VIV1FRSS8yMDE5MDYyNC9ldS1jZW50cmFsLTEvczMvYXdzNF9yZXF1ZXN0In0sIHsieC1hbXotZGF0ZSI6ICIyMDE5MDYyNFQxMDA3MzJaIn1dfQ==" \
    x-amz-algorithm="AWS4-HMAC-SHA256" \
    x-amz-credential="AKIAXL7EAGDQQGEHWQQI/20190624/eu-central-1/s3/aws4_request" \
    x-amz-date="20190624T100732Z" \
    x-amz-signature="df66bb15840e3178b51c8abc38f52647f18a2eb4b94c19cca3ebca95f1dc6f77" \
    file@~/Documents/sample.pdf
    ```
    
    Response:
    ```
    HTTP/1.1 204 No Content
    (...headers...)
    ```

3. Get `"data"` from the `MediaUploadRequest` (it should be ready after a short while):

    Request:
    ```
    http --follow https://dive-networks.com/api/rpc/34/get_media_upload_request?id=8 \
    Authorization:"Token your-api-token-here"
    ```
    
    Response:
    ```
    HTTP/1.1 200 OK
    (...headers...)
    
    {
        "result": {
            "created_at": "2019-06-24T06:07:32.336676-04:00", 
            "data": {
                "image_height": 792, 
                "image_url": "https://cdn.filestackcontent.com/65eRmicRHGyN6TV3tWHz", 
                "image_width": 612, 
                "pdf_height": 792, 
                "pdf_numpages": 2, 
                "pdf_thumbnail_url": "https://cdn.filestackcontent.com/AgoN6GqRvGwiBRbkqVrwXz/resize=width:100,height:100/\"https://cdn.filestackcontent.com/65eRmicRHGyN6TV3tWHz\"", 
                "pdf_url": "https://cdn.filestackcontent.com/TC2dLmLTJ2WpsYpgqjN5", 
                "pdf_width": 612, 
                "uploaded_file_size_bytes": 3028
            }, 
            "expires_at": "2019-06-24T06:17:31.869985-04:00", 
            "id": 8, 
            "media_type": "pdf", 
            "presigned_s3_post": {
                "fields": {
                    "key": "pdfs/890b50de-aefe-4dff-831d-5d0c4afa1c59", 
                    "policy": "eyJleHBpcmF0aW9uIjogIjIwMTktMDYtMjRUMTA6MTk6MTVaIiwgImNvbmRpdGlvbnMiOiBbWyJjb250ZW50LWxlbmd0aC1yYW5nZSIsIDAsIDIwOTcxNTIwXSwgeyJidWNrZXQiOiAiZGl2ZS1tZWRpYS11cGxvYWQtdGVzdC0yMjA0MjAxOSJ9LCB7ImtleSI6ICJwZGZzLzg5MGI1MGRlLWFlZmUtNGRmZi04MzFkLTVkMGM0YWZhMWM1OSJ9LCB7IngtYW16LWFsZ29yaXRobSI6ICJBV1M0LUhNQUMtU0hBMjU2In0sIHsieC1hbXotY3JlZGVudGlhbCI6ICJBS0lBWEw3RUFHRFFRR0VIV1FRSS8yMDE5MDYyNC9ldS1jZW50cmFsLTEvczMvYXdzNF9yZXF1ZXN0In0sIHsieC1hbXotZGF0ZSI6ICIyMDE5MDYyNFQxMDA5MTVaIn1dfQ==", 
                    "x-amz-algorithm": "AWS4-HMAC-SHA256", 
                    "x-amz-credential": "AKIAXL7EAGDQQGEHWQQI/20190624/eu-central-1/s3/aws4_request", 
                    "x-amz-date": "20190624T100915Z", 
                    "x-amz-signature": "dd267bcb808a26d068807a3cad9112fd5f0a5e7573855183e3ae3f152455b553"
                }, 
                "url": "https://dive-media-upload-test-22042019.s3.amazonaws.com/"
            }, 
            "status": "succeeded", 
            "updated_at": "2019-06-24T06:09:15.662550-04:00"
        }
    }
    ```

4. Add Post:

    `body.json`:
    ```
    {
      "template": "pdf",
      "title": "Look at that PDF!",
      "content_zones": [
        15
      ],
      "image_height": 792,
      "image_url": "https://cdn.filestackcontent.com/65eRmicRHGyN6TV3tWHz",
      "image_width": 612,
      "pdf_height": 792,
      "pdf_numpages": 2,
      "pdf_thumbnail_url": "https://cdn.filestackcontent.com/AgoN6GqRvGwiBRbkqVrwXz/resize=width:100,height:100/\"https://cdn.filestackcontent.com/65eRmicRHGyN6TV3tWHz\"",
      "pdf_url": "https://cdn.filestackcontent.com/TC2dLmLTJ2WpsYpgqjN5",
      "pdf_width": 612,
      "uploaded_file_size_bytes": 3028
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
            "body": null, 
            "content_zones": [
                15
            ], 
            "duration": null, 
            "frequency": 300, 
            "fullscreen_playback": false, 
            "id": 13357, 
            "iframe_url": null, 
            "image_height": 792, 
            "image_layout": "auto", 
            "image_url": "https://cdn.filestackcontent.com/65eRmicRHGyN6TV3tWHz", 
            "image_width": 612, 
            "intro_background_color": null, 
            "intro_text_color": null, 
            "is_published": true, 
            "media_type": null, 
            "override_end": null, 
            "override_start": null, 
            "pdf_height": 792, 
            "pdf_numpages": 2, 
            "pdf_thumbnail_url": "https://cdn.filestackcontent.com/AgoN6GqRvGwiBRbkqVrwXz/resize=width:100,height:100/\"https://cdn.filestackcontent.com/65eRmicRHGyN6TV3tWHz\"", 
            "pdf_url": "https://cdn.filestackcontent.com/TC2dLmLTJ2WpsYpgqjN5", 
            "pdf_width": 612, 
            "priority": "low", 
            "schedule_end": "2019-07-01T06:12:26.174390-04:00", 
            "schedule_start": "2019-06-24T06:12:26.174363-04:00", 
            "show_data_source_in_player": true, 
            "show_post_in_player_window": true, 
            "show_publication_time": false, 
            "show_text_in_ticker": false, 
            "show_title_in_player": true, 
            "subtitle": null, 
            "template": "pdf", 
            "text_color": null, 
            "text_layout": "auto", 
            "title": "Look at that PDF!", 
            "uploaded_file_s3_bucket": "", 
            "uploaded_file_s3_key": "", 
            "uploaded_file_size_bytes": 3028, 
            "video_filename": null, 
            "video_url": null, 
            "youtube_url": null
        }
    }
    ```
