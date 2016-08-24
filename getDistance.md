```c++
// 2D
inline short getDistance(const Vec2& other) const
{
    return (short)MAX(fabsf(other.x - this->x), fabsf(other.y - this->y));
}

// 3D
inline short getDistance(const Vec3& other) const
{
    auto max =  (short)MAX(fabsf(other.x - this->x), fabsf(other.y - this->y));
    return (short)MAX(max,fabsf(other.z - this->z));
}

```