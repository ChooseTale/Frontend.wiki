
- no-cors 모드 & Uncaught (in promise) Error
```tsx
const response = await fetch(`${API_URL}/game`, {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
  },
  body: JSON.stringify(formData),
  mode: "no-cors",
});
```
no-cors를 사용할 경우, response body가 불투명하게 되어 접근할 수 없습니다. => await response.json() 실행이 실패하게 됨
![image](https://github.com/user-attachments/assets/1a9608b8-150a-4f5a-ac0b-0bafcca30d8c)
