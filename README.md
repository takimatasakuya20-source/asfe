#include <vector>
#include <iostream>
#include <cmath>

// 物理演算用構造体
struct Vector3 {
    float x, y, z;
    Vector3 operator+(const Vector3& v) const { return {x + v.x, y + v.y, z + v.z}; }
    void operator+=(const Vector3& v) { x += v.x; y += v.y; z += v.z; }
    Vector3 operator*(float s) const { return {x * s, y * s, z * s}; }
    void operator*=(float s) { x *= s; y *= s; z *= s; }
    float Dot(const Vector3& v) const { return x * v.x + y * v.y + z * v.z; }
    float Length() const { return std::sqrt(x * x + y * y + z * z); }
};

// 弾丸クラス
struct Bullet {
    Vector3 pos;
    Vector3 vel;
    bool isActive = true;
};

// プレイヤー・レジェンドクラス
class ApexPlayer {
private:
    Vector3 position;
    Vector3 velocity;
    std::vector<Bullet> magazine;

    // 定数（Apexのフィーリングに近い数値）
    const float FRICTION = 4.0f;
    const float AIR_ACCEL = 100.0f; 
    const float GRAVITY = 9.8f;

public:
    // --- 1. キャラコン（ストレイフ/移動）セクション ---
    void UpdateMovement(Vector3 wishDir, float wishSpeed, float dt, bool isGrounded) {
        float currentSpeed = velocity.Dot(wishDir);
        float addSpeed = wishSpeed - currentSpeed;

        if (addSpeed > 0) {
            // 地上なら通常の摩擦、空中ならAIR_ACCELで「曲がる」
            float accelRate = isGrounded ? 10.0f : AIR_ACCEL;
            float accelSpeed = accelRate * dt * wishSpeed;
            if (accelSpeed > addSpeed) accelSpeed = addSpeed;
            velocity += wishDir * accelSpeed;
        }

        // 摩擦の適用（地上のみ）
        if (isGrounded) {
            float speed = velocity.Length();
            float drop = speed * FRICTION * dt;
            velocity *= std::max(speed - drop, 0.0f) / std::max(speed, 1.0f);
        }

        // 重力
        velocity.y -= GRAVITY * dt;
        position += velocity * dt;
    }

    // --- 2. 射撃（プロジェクトタイル）セクション ---
    void FireWeapon(Vector3 aimDir, float muzzleVelocity) {
        Bullet b;
        b.pos = this->position;
        b.vel = aimDir * muzzleVelocity;
        magazine.push_back(b);
        std::cout << "弾丸発射！ 速度: " << muzzleVelocity << std::endl;
    }

    void UpdateBullets(float dt) {
        for (auto& b : magazine) {
            if (!b.isActive) continue;

            // 弾道落下（Bullet Drop）
            b.vel.y -= GRAVITY * 1.5f * dt; // Apexは少し重力が強め
            b.pos += b.vel * dt;

            // 当たり判定（簡易版）
            if (b.pos.y < 0) {
                b.isActive = false;
                std::cout << "着弾地点: x=" << b.pos.x << " z=" << b.pos.z << std::endl;
            }
        }
    }
};
