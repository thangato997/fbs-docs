# Bổ sung nhỏ cho `openapi.yaml` v1.0 & Đồng bộ DB (`SETUP-04` + `BE-02`)

`openapi.yaml` v1.0 mới nhất (44 path, 92 schema) đã có đủ toàn bộ response schema. Tài liệu này liệt kê **4 endpoint nhỏ còn thiếu** so với Wireframe/Token và **file migration `V2__schema_align.sql`** để PostgreSQL khớp 100% với OpenAPI.

---

## 1. Bốn endpoint cần bổ sung vào `openapi.yaml` (Ticket `SETUP-04`)

### 1.1. `POST /auth/refresh` (làm mới JWT khi dùng `refreshToken` trong `AuthTokenData`)

```yaml
  /auth/refresh:
    post:
      tags: [Auth]
      summary: Làm mới accessToken bằng refreshToken
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required: [refreshToken]
              properties:
                refreshToken:
                  type: string
                  example: rt_8f7a6d5c4b3a2910
      responses:
        '200':
          description: Cấp cặp accessToken / refreshToken mới.
          content:
            application/json:
              schema:
                allOf:
                  - $ref: '#/components/schemas/BaseSuccessResponse'
                  - type: object
                    required: [data]
                    properties:
                      data:
                        $ref: '#/components/schemas/AuthTokenData'
        '401':
          description: Refresh token không hợp lệ hoặc đã hết hạn.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ApiErrorResponse'
```

### 1.2. `GET /admin/bookings/{id}` (Drawer chi tiết & `auditTimeline` cho `ADM-02`)

```yaml
  /admin/bookings/{id}:
    get:
      tags: [Admin & CSKH]
      security: [{ BearerAuth: [] }]
      summary: Xem chi tiết 1 đơn đặt chỗ kèm Audit Timeline (ADM-02)
      parameters:
        - name: id
          in: path
          required: true
          schema: { type: integer, format: int64 }
      responses:
        '200':
          description: Chi tiết booking, hành khách, thanh toán, vé và timeline Audit Log.
          content:
            application/json:
              schema:
                allOf:
                  - $ref: '#/components/schemas/BaseSuccessResponse'
                  - type: object
                    required: [data]
                    properties:
                      data:
                        allOf:
                          - $ref: '#/components/schemas/BookingLookupData'
                          - type: object
                            properties:
                              auditTimeline:
                                type: array
                                items:
                                  $ref: '#/components/schemas/AuditTimelineEntry'
        '401':
          description: Chưa đăng nhập.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ApiErrorResponse'
        '403':
          description: Không đủ quyền RBAC.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ApiErrorResponse'
        '404':
          description: Không tìm thấy booking.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ApiErrorResponse'
```

### 1.3 & 1.4. `GET /admin/airlines` & `GET /admin/aircrafts` (Dropdown tạo chuyến bay `ADM-07`)

```yaml
  /admin/airlines:
    get:
      tags: [Admin & CSKH]
      security: [{ BearerAuth: [] }]
      summary: Danh sách hãng hàng không cho form ADM-07
      responses:
        '200':
          description: Danh sách hãng bay đang hoạt động.
          content:
            application/json:
              schema:
                allOf:
                  - $ref: '#/components/schemas/BaseSuccessResponse'
                  - type: object
                    required: [data]
                    properties:
                      data:
                        type: array
                        items:
                          type: object
                          required: [id, codeIata, name, isActive]
                          properties:
                            id: { type: integer, format: int64 }
                            codeIata: { type: string, example: VN }
                            name: { type: string, example: Vietnam Airlines }
                            logoUrl: { type: string, nullable: true }
                            isActive: { type: boolean }

  /admin/aircrafts:
    get:
      tags: [Admin & CSKH]
      security: [{ BearerAuth: [] }]
      summary: Danh sách loại tàu bay & sức chứa ghế cho form ADM-07
      parameters:
        - name: airlineId
          in: query
          required: false
          schema: { type: integer, format: int64 }
      responses:
        '200':
          description: Danh sách tàu bay.
          content:
            application/json:
              schema:
                allOf:
                  - $ref: '#/components/schemas/BaseSuccessResponse'
                  - type: object
                    required: [data]
                    properties:
                      data:
                        type: array
                        items:
                          type: object
                          required: [id, airlineId, modelName, seatCapacity]
                          properties:
                            id: { type: integer, format: int64 }
                            airlineId: { type: integer, format: int64 }
                            modelName: { type: string, example: Airbus A321 }
                            seatCapacity: { type: integer, example: 184 }
```

---

## 2. Script đồng bộ DB (`V2__schema_align.sql` – Ticket `BE-02`)

```sql
-- ============================================================================
-- V2__schema_align.sql: Đồng bộ V1 DDL với OpenAPI v1.0 & Auth Token flow
-- Lưu ý: Khóa tạm ghế 30s dùng Redis (SET NX EX 30) theo đúng SRS §2.4,
-- không thêm cột giữ tạm vào seat_inventories.
-- ============================================================================

CREATE TABLE auth_tokens (
    id          BIGSERIAL PRIMARY KEY,
    user_id     BIGINT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    token_type  VARCHAR(20) NOT NULL CHECK (token_type IN ('OTP_VERIFY', 'RESET_PASSWORD', 'REFRESH')),
    token_hash  VARCHAR(255) NOT NULL,
    expires_at  TIMESTAMPTZ NOT NULL,
    used_at     TIMESTAMPTZ,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_auth_tokens_lookup ON auth_tokens(user_id, token_type, expires_at);

ALTER TABLE saved_passengers
    ADD COLUMN document_type VARCHAR(20) NOT NULL DEFAULT 'PASSPORT'
        CHECK (document_type IN ('CCCD', 'PASSPORT', 'BIRTH_CERT')),
    ADD COLUMN loyalty_card_number VARCHAR(40);

ALTER TABLE flights
    ADD COLUMN delay_minutes INT NOT NULL DEFAULT 0 CHECK (delay_minutes >= 0);

ALTER TABLE flight_fare_classes
    ADD COLUMN is_popular BOOLEAN NOT NULL DEFAULT FALSE,
    ADD COLUMN seat_selection_free BOOLEAN NOT NULL DEFAULT FALSE;
```

---

## 3. Cấu hình tĩnh gợi ý (`ancillary-catalog.yml` – Ticket `BE-16` / `BE-07`)

```yaml
fbs:
  pricing:
    child-base-fare-ratio: 0.75   # CHD = 75% Base Fare của ADT
    infant-base-fare-ratio: 0.10  # INF = 10% Base Fare của ADT
    service-fee-vnd: 60000        # Phí dịch vụ mặc định (không hoàn khi hoàn tự nguyện BR-12)
  ancillaries:
    baggage:
      - code: BAG_15KG
        weight-kg: 15
        price: 220000
      - code: BAG_20KG
        weight-kg: 20
        price: 280000
      - code: BAG_30KG
        weight-kg: 30
        price: 420000
    meals:
      - code: MEAL_TERIYAKI
        price: 120000
      - code: MEAL_VEG
        price: 110000
    insurance:
      - code: INS_FLIGHT_CARE
        price-per-passenger: 85000
```
