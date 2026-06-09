# YouTube Video Processing Skill

Hướng dẫn đọc và xử lý nội dung video YouTube: lấy transcript/phụ đề, tóm tắt, dịch sang tiếng Việt, và trích xuất thông tin.

---

## Cài đặt

```bash
pip install youtube-transcript-api anthropic
```

---

## 1. Lấy Transcript / Phụ Đề

### Lấy transcript mặc định

```python
from youtube_transcript_api import YouTubeTranscriptApi

def get_transcript(video_id: str, languages: list[str] = ["en", "vi"]) -> str:
    """
    Lấy transcript của video YouTube.
    video_id: ID video (phần sau ?v= trong URL), ví dụ: 'dQw4w9WgXcQ'
    """
    transcript_list = YouTubeTranscriptApi.get_transcript(video_id, languages=languages)
    return " ".join(item["text"] for item in transcript_list)


def get_transcript_with_timestamps(video_id: str) -> list[dict]:
    """Lấy transcript kèm timestamp (start, duration, text)."""
    return YouTubeTranscriptApi.get_transcript(video_id)
```

### Lấy tất cả ngôn ngữ có sẵn

```python
from youtube_transcript_api import YouTubeTranscriptApi

def list_available_transcripts(video_id: str):
    transcript_list = YouTubeTranscriptApi.list_transcripts(video_id)
    for transcript in transcript_list:
        print(f"  [{transcript.language_code}] {transcript.language} "
              f"{'(auto-generated)' if transcript.is_generated else ''}")
```

### Lấy transcript từ URL đầy đủ

```python
from urllib.parse import urlparse, parse_qs

def extract_video_id(url: str) -> str:
    parsed = urlparse(url)
    if parsed.hostname in ("youtu.be",):
        return parsed.path.lstrip("/")
    if parsed.hostname in ("www.youtube.com", "youtube.com"):
        qs = parse_qs(parsed.query)
        return qs["v"][0]
    raise ValueError(f"Không nhận ra URL YouTube: {url}")


def get_transcript_from_url(url: str) -> str:
    video_id = extract_video_id(url)
    return get_transcript(video_id)
```

---

## 2. Tóm Tắt Nội Dung

Dùng Claude API để tóm tắt transcript:

```python
import anthropic

client = anthropic.Anthropic()


def summarize_transcript(transcript: str, language: str = "Vietnamese") -> str:
    """Tóm tắt transcript bằng ngôn ngữ chỉ định."""
    message = client.messages.create(
        model="claude-opus-4-8",
        max_tokens=1024,
        messages=[
            {
                "role": "user",
                "content": (
                    f"Hãy tóm tắt nội dung sau đây bằng {language}. "
                    "Trình bày dưới dạng các ý chính ngắn gọn, rõ ràng:\n\n"
                    f"{transcript}"
                ),
            }
        ],
    )
    return message.content[0].text


def summarize_youtube_video(video_url: str) -> str:
    transcript = get_transcript_from_url(video_url)
    return summarize_transcript(transcript)
```

---

## 3. Dịch Sang Tiếng Việt

### Dịch transcript

```python
def translate_to_vietnamese(text: str) -> str:
    """Dịch văn bản sang tiếng Việt."""
    message = client.messages.create(
        model="claude-opus-4-8",
        max_tokens=4096,
        messages=[
            {
                "role": "user",
                "content": (
                    "Hãy dịch đoạn văn bản sau sang tiếng Việt tự nhiên, "
                    "giữ nguyên ý nghĩa và ngữ cảnh:\n\n"
                    f"{text}"
                ),
            }
        ],
    )
    return message.content[0].text
```

### Dịch transcript dài (chia đoạn)

```python
def translate_long_transcript(transcript: str, chunk_size: int = 3000) -> str:
    """Dịch transcript dài bằng cách chia thành nhiều đoạn."""
    words = transcript.split()
    chunks = [
        " ".join(words[i : i + chunk_size])
        for i in range(0, len(words), chunk_size)
    ]
    translated_chunks = [translate_to_vietnamese(chunk) for chunk in chunks]
    return "\n\n".join(translated_chunks)
```

---

## 4. Trích Xuất Thông Tin Cụ Thể

### Trích xuất theo yêu cầu tự do

```python
def extract_information(transcript: str, query: str) -> str:
    """
    Trích xuất thông tin cụ thể từ transcript.
    Ví dụ query: 'Liệt kê tất cả các sản phẩm được đề cập'
    """
    message = client.messages.create(
        model="claude-opus-4-8",
        max_tokens=2048,
        messages=[
            {
                "role": "user",
                "content": (
                    f"Từ transcript sau, hãy: {query}\n\n"
                    "Trả lời bằng tiếng Việt, rõ ràng và có cấu trúc.\n\n"
                    f"Transcript:\n{transcript}"
                ),
            }
        ],
    )
    return message.content[0].text
```

### Trích xuất có cấu trúc (JSON)

```python
import json


def extract_structured_info(transcript: str) -> dict:
    """Trích xuất thông tin có cấu trúc: chủ đề, điểm chính, từ khóa, hành động."""
    message = client.messages.create(
        model="claude-opus-4-8",
        max_tokens=2048,
        messages=[
            {
                "role": "user",
                "content": (
                    "Phân tích transcript sau và trả về JSON với cấu trúc:\n"
                    "{\n"
                    '  "chu_de": "chủ đề chính của video",\n'
                    '  "diem_chinh": ["điểm 1", "điểm 2", ...],\n'
                    '  "tu_khoa": ["từ khóa 1", "từ khóa 2", ...],\n'
                    '  "hanh_dong_de_xuat": ["hành động 1", ...],\n'
                    '  "do_dai_uoc_tinh": "ngắn/trung bình/dài"\n'
                    "}\n\n"
                    f"Transcript:\n{transcript}"
                ),
            }
        ],
    )
    raw = message.content[0].text
    # Tách phần JSON nếu model trả về thêm văn bản xung quanh
    start = raw.find("{")
    end = raw.rfind("}") + 1
    return json.loads(raw[start:end])
```

---

## 5. Pipeline Hoàn Chỉnh

```python
def process_youtube_video(video_url: str) -> dict:
    """
    Xử lý đầy đủ một video YouTube:
    - Lấy transcript
    - Tóm tắt tiếng Việt
    - Trích xuất thông tin có cấu trúc
    """
    print(f"Đang xử lý: {video_url}")

    video_id = extract_video_id(video_url)

    # Lấy transcript (ưu tiên tiếng Việt, fallback tiếng Anh)
    try:
        transcript = get_transcript(video_id, languages=["vi", "en"])
    except Exception as e:
        raise RuntimeError(f"Không thể lấy transcript: {e}") from e

    # Xử lý song song các tác vụ
    summary = summarize_transcript(transcript)
    structured = extract_structured_info(transcript)

    return {
        "video_id": video_id,
        "transcript": transcript,
        "summary_vi": summary,
        "structured_info": structured,
    }


if __name__ == "__main__":
    url = "https://www.youtube.com/watch?v=dQw4w9WgXcQ"
    result = process_youtube_video(url)

    print("\n=== TÓM TẮT ===")
    print(result["summary_vi"])

    print("\n=== THÔNG TIN CẤU TRÚC ===")
    info = result["structured_info"]
    print(f"Chủ đề: {info['chu_de']}")
    print("Điểm chính:")
    for point in info["diem_chinh"]:
        print(f"  - {point}")
```

---

## Xử Lý Lỗi Thường Gặp

| Lỗi | Nguyên nhân | Cách xử lý |
|-----|-------------|------------|
| `TranscriptsDisabled` | Video tắt phụ đề | Thử ngôn ngữ khác hoặc báo người dùng |
| `NoTranscriptFound` | Không có transcript cho ngôn ngữ yêu cầu | Dùng `list_available_transcripts()` để kiểm tra |
| `VideoUnavailable` | Video bị xóa/riêng tư | Kiểm tra URL và quyền truy cập |
| Transcript quá dài | Vượt giới hạn context | Dùng `translate_long_transcript()` chia đoạn |

```python
from youtube_transcript_api import (
    TranscriptsDisabled,
    NoTranscriptFound,
    VideoUnavailable,
)


def safe_get_transcript(video_id: str) -> str | None:
    try:
        return get_transcript(video_id)
    except TranscriptsDisabled:
        print("Video này đã tắt phụ đề.")
    except NoTranscriptFound:
        print("Không tìm thấy transcript. Đang liệt kê ngôn ngữ có sẵn...")
        list_available_transcripts(video_id)
    except VideoUnavailable:
        print("Video không khả dụng (bị xóa hoặc riêng tư).")
    return None
```
