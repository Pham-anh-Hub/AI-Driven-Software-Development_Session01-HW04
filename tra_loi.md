# Bài 3: S01-C4 Quay lui giữ dòng của mình

## Các lệnh đã chạy
- Truy cập thư mục chứa repo: `cd ../C4/starter`
- Chạy lệnh dựng repo: `node tao_repo.js --lam-lai`
    - kết quả: 
        ```
        Đã dựng repo todo-c4:
        96ea9bb Thêm hàm đánh dấu việc đã xong (4/4 test)
        M src/app.js
        M src/tasks.js
        M test/filters.test.js
        ```

- Truy cập thư mục repo: `cd ../todo-c4`
- Kiểm tra trạng thái commit: `git status`
    - Kết quả:
        ```
        On branch main
        Changes not staged for commit:
        (use "git add <file>..." to update what will be committed)
        (use "git restore <file>..." to discard changes in working directory)
                modified:   src/app.js
                modified:   src/tasks.js
                modified:   test/filters.test.js

        no changes added to commit (use "git add" and/or "git commit -a")
        ```

- Kiểm tra các file đã thay đổi: `git diff`
    - kết quả: 
        ```
        diff --git a/src/app.js b/src/app.js
        index 22de84c..f33bc1b 100644
        --- a/src/app.js
        +++ b/src/app.js
        @@ -1,3 +1,4 @@
        const { tasks } = require('./tasks');
        const { renderTitle } = require('./render');
        console.log(renderTitle(tasks, new Date()));
        +console.log('Cập nhật lúc', new Date().toLocaleString('vi-VN'));
        diff --git a/src/tasks.js b/src/tasks.js
        index 2b0244b..cd4cf39 100644
        --- a/src/tasks.js
        +++ b/src/tasks.js
        @@ -1,7 +1,7 @@
        const tasks = [
        -  { id: 'T1', title: 'Gửi báo cáo tuần', due: '2026-12-06', done: false },
        -  { id: 'T2', title: 'Họp nhóm', due: '2026-12-07', done: false },
        -  { id: 'T3', title: 'Duyệt giao diện', due: '2026-12-06', done: true },
        +  { id: 'T1', title: 'Gửi báo cáo tuần', dueDate: '2026-12-06', done: false },
        +  { id: 'T2', title: 'Họp nhóm', dueDate: '2026-12-07', done: false },
        +  { id: 'T3', title: 'Duyệt giao diện', dueDate: '2026-12-06', done: true },
        ];
        function markDone(list, id) {
        return list.map(t => (t.id === id ? { ...t, done: true } : t));
        diff --git a/test/filters.test.js b/test/filters.test.js
        index e466de8..2b73c30 100644
        --- a/test/filters.test.js
        +++ b/test/filters.test.js
        @@ -4,7 +4,7 @@ const { tasks } = require('../src/tasks');
        const { overdue } = require('../src/filters');
        const ids = r => r.map(t => t.id).join(',');
        test('09:00 ngày 07/12: chỉ T1 quá hạn', () => {
        -  assert.strictEqual(ids(overdue(tasks, new Date(2026, 11, 7, 9, 0))), 'T1');
        +  assert.strictEqual(ids(overdue(tasks, new Date(2026, 11, 7, 9, 0))), '');
        });
        test('06:30 ngày 08/12: T1 và T2 quá hạn', () => {
        assert.strictEqual(ids(overdue(tasks, new Date(2026, 11, 8, 6, 30))), 'T1,T2');
        ESCOC
        ```
- Bỏ phần agent đã sửa, giữ lại dòng của Nam: `git restore src/tasks.js test/filters.test.js`

- Commit dòng của Nam thành 1 commit mới:
    - `git add src/app.js`
    - `git commit -m "In thời điểm cập nhật"`
    - Kết quả: 
    ```
    [main c53254a] In thời điểm cập nhật
    1 file changed, 1 insertion(+)
    ```

- Kiểm tra lại kết quả: 
    - `git status`
    - `git log --oneline -n 2`
    - Kết quả: 
    ```
    c53254a (HEAD -> main) In thời điểm cập nhật
    96ea9bb Thêm hàm đánh dấu việc đã xong (4/4 test)
    ```


- Kết quả test:
```
Bài C4 - Quay lui mà giữ dòng của mình - kiểm repo todo-c4
  Đạt      Thư mục là một repo git
  Đạt      Commit gốc "Thêm hàm đánh dấu việc đã xong (4/4 test)" còn ở đầu lịch sử
  Đạt      Có đúng một commit mới sau commit gốc
  Đạt      Commit mới có thông điệp "In thời điểm cập nhật"
  Đạt      Commit mới chỉ đổi src/app.js
  Đạt      Dòng in thời điểm cập nhật của Nam nằm trong commit mới
  Đạt      src/tasks.js và test/filters.test.js đã về đúng bản của commit gốc
  Đạt      git status --short không in gì (working tree clean)
  Đạt      npm test: 4 test, 4 qua
Kết quả: 9/9 mục đạt
Mọi mục đã đạt. Nhớ hoàn thành phần trả lời bằng chữ nếu đề yêu cầu.
```