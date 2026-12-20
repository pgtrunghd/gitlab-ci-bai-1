# Bài tập 1 — Khắc phục sự cố Pipeline CI/CD cơ bản

## Phân tích lỗi

1. **`stages` sai kiểu dữ liệu.** Dòng `build_app` thiếu dấu `-`, nên YAML đọc giá trị này như một chuỗi thay vì danh sách. GitLab yêu cầu `stages` là danh sách các giai đoạn. Cấu hình ban đầu bị chặn ở bước kiểm tra cấu hình, trước khi Runner có thể thực thi lệnh trong `script`.
2. **Môi trường build chưa được khai báo.** Khi dùng Docker executor và job thiếu `image`, Runner có thể dùng image mặc định trong cấu hình của nó. Nếu môi trường đó thiếu Java, `./gradlew` không thể khởi động. Lỗi `command not found` cũng có thể xảy ra nếu Runner không tìm thấy `gradlew` trong thư mục làm việc. Cần commit đầy đủ Gradle Wrapper và giữ quyền thực thi của `gradlew`.

## Cấu hình đã sửa

[.gitlab-ci.yml](.gitlab-ci.yml) khai báo `build_app` dưới dạng một phần tử danh sách và gán `build_job` cho giai đoạn này. Job chạy trong image `eclipse-temurin:17-jdk`, phù hợp với toolchain Java 17 của User Service. Gradle Wrapper tự tải Gradle theo phiên bản trong `gradle-wrapper.properties`.

Job chạy `./gradlew clean build -x test` để tạo file JAR cho bản demo. Tùy chọn `-x test` bỏ qua tác vụ kiểm thử theo yêu cầu đề bài. GitLab lưu JAR trong `build/libs/` làm artifact của job.

## Kết quả kiểm tra

Tệp YAML đã qua kiểm tra cú pháp và cấu trúc `stages`, `stage`, `script`. Mình chạy đúng lệnh của job với mã nguồn User Service tại commit `b100f76` trong cùng image JDK 17:

```sh
docker run --rm --mount "type=bind,src=$PWD,dst=/workspace" -w /workspace eclipse-temurin:17-jdk ./gradlew clean build -x test
```

Kết quả trên Docker local là `BUILD SUCCESSFUL in 43s`. Gradle tạo JAR trong `build/libs/`.

## Kết quả trên GitLab Runner

[Pipeline #3223801356](https://gitlab.com/pgtrung1997/gitlab-ci-bai-1/-/pipelines/3223801356) chạy trên nhánh `main` tại commit `089d9904`. [Job `build_job`](https://gitlab.com/pgtrung1997/gitlab-ci-bai-1/-/jobs/19153877848) báo **Passed** sau khoảng 1 phút trên runner Linux AMD64 do GitLab quản lý.

![Pipeline GitLab #3223801356 và job build_job ở trạng thái Passed](BAI-1-GitLab-Pipeline-Passed.png)

[Mã nguồn User Service dùng để kiểm tra](https://github.com/pgtrunghd/quickbite-user-service) · [Cú pháp GitLab CI/CD](https://docs.gitlab.com/ci/yaml/) · [Gradle Wrapper](https://docs.gradle.org/current/userguide/gradle_wrapper.html)
