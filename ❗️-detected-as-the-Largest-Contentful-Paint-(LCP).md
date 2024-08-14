![image](https://github.com/user-attachments/assets/8d41279b-a952-44e9-86d6-f00f56f2a839)

예시와 같이 LCP에 해당하는 CarouselItem의 로딩 속도를 개선하기 위해 Image 컴포넌트의 priority를 설정할 수 있습니다.
![image](https://github.com/user-attachments/assets/24a4ceae-452d-4547-b264-b8521d5d4796)

```tsx
<Image
  src={src}
  alt={`thumbnail image ${thumbnail.id}`}
  className="rounded-md object-cover border"
  fill
  onError={handleError}
  priority={idx <= 1}
/>
```