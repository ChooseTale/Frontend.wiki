![image](https://github.com/user-attachments/assets/322da7d6-411a-47c9-bd45-135a9dbf90e4)

fill 속성을 추가하면, size props도 추가해야 합니다.

```tsx
<Image
  src={src}
  alt={`thumbnail image ${thumbnail.id}`}
  className="rounded-md object-cover border"
  onError={handleError}
  fill
  priority={idx <= 1}
  sizes="(max-width: 600px) 80vw, 400px" // 이미지: 가장 큰 경우 400px, 600이하에서는 80vw 
/>
```