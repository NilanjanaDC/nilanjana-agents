---
name: identity-auth
description: Use this skill when implementing authentication, authorization, and identity management in applications. Provides patterns for JWT, OAuth2, SAML, and RBAC.
category: security
version: 1.0.0
---

# Identity & Authentication Patterns Skill

This skill defines standards and patterns for implementing secure authentication, authorization, and identity management in modern applications.

## Core Concepts

### 1. Authentication vs Authorization
- **Authentication**: Verifying user identity ("Who are you?")
- **Authorization**: Verifying user permissions ("What can you do?")

## JWT-Based Authentication Pattern (Recommended)

### 1. Token Structure

**JWT Format**: `header.payload.signature`

```typescript
// Standard JWT payload structure
{
  "iss": "https://api.company.com",           // Issuer
  "sub": "user-id-12345",                     // Subject (user ID)
  "aud": "api",                               // Audience
  "iat": 1677600000,                          // Issued at
  "exp": 1677603600,                          // Expiration (1 hour)
  "nbf": 1677600000,                          // Not before
  "jti": "unique-token-id",                   // JWT ID (prevent replay)
  "scope": ["read:user", "write:posts"],      // Permissions
  "email": "user@example.com",                // Optional claims
  "role": "admin"                             // Optional claims
}
```

### 2. Token Generation

```typescript
import jwt from 'jsonwebtoken';
import crypto from 'crypto';

class JWTTokenManager {
  private readonly secret: string;
  private readonly refreshSecret: string;

  constructor() {
    // Load from secure environment
    this.secret = process.env.JWT_SECRET!;
    this.refreshSecret = process.env.JWT_REFRESH_SECRET!;
  }

  /**
   * Generate access token (short-lived)
   * 
   * GDPR Note: No sensitive personal data in token payload
   * Token is visible in logs and can be decoded by client
   */
  generateAccessToken(userId: string, userRole: string): string {
    const payload = {
      sub: userId,
      role: userRole,
      type: "access"
    };

    return jwt.sign(payload, this.secret, {
      expiresIn: "1h",          // Short expiry for access tokens
      issuer: "api.company.com",
      audience: "api",
      jti: crypto.randomUUID()  // Prevent token reuse
    });
  }

  /**
   * Generate refresh token (long-lived)
   * Store in secure, httpOnly cookie
   */
  generateRefreshToken(userId: string): string {
    const payload = {
      sub: userId,
      type: "refresh"
    };

    return jwt.sign(payload, this.refreshSecret, {
      expiresIn: "7d",
      issuer: "api.company.com",
      jti: crypto.randomUUID()
    });
  }

  /**
   * Verify and decode token
   */
  verifyToken(token: string): any {
    try {
      return jwt.verify(token, this.secret, {
        issuer: "api.company.com",
        audience: "api"
      });
    } catch (error) {
      if (error instanceof jwt.TokenExpiredError) {
        throw new Error("Token has expired");
      }
      if (error instanceof jwt.JsonWebTokenError) {
        throw new Error("Invalid token signature");
      }
      throw error;
    }
  }

  /**
   * Rotate refresh token on each use
   * Prevents token fixation attacks
   */
  rotateRefreshToken(oldToken: string): string {
    const decoded = jwt.verify(oldToken, this.refreshSecret) as any;
    return this.generateRefreshToken(decoded.sub);
  }
}
```

### 3. Secure Cookie Configuration

```typescript
import { Response } from 'express';

class CookieManager {
  static setAccessTokenCookie(
    res: Response,
    token: string,
    options: { secure?: boolean } = {}
  ) {
    res.cookie('accessToken', token, {
      httpOnly: true,           // Not accessible via JavaScript (XSS protection)
      secure: options.secure ?? process.env.NODE_ENV === 'production',
      sameSite: 'strict',       // CSRF protection
      maxAge: 60 * 60 * 1000,   // 1 hour
      path: '/',
      domain: undefined         // Only sent to exact domain
    });
  }

  static setRefreshTokenCookie(
    res: Response,
    token: string,
    options: { secure?: boolean } = {}
  ) {
    res.cookie('refreshToken', token, {
      httpOnly: true,           // Secure: not accessible from JS
      secure: options.secure ?? process.env.NODE_ENV === 'production',
      sameSite: 'strict',       // Prevent cross-site cookie sending
      maxAge: 7 * 24 * 60 * 60 * 1000,  // 7 days
      path: '/auth/refresh',    // Only sent to refresh endpoint
      domain: undefined
    });
  }

  static clearAuthCookies(res: Response) {
    res.clearCookie('accessToken', { path: '/' });
    res.clearCookie('refreshToken', { path: '/auth/refresh' });
  }
}
```

## OAuth2 Flow (for Third-Party Integration)

### 1. Authorization Code Flow (Recommended for Web Apps)

```typescript
import { Router, Request, Response } from 'express';
import axios from 'axios';

const router = Router();

/**
 * Step 1: Redirect user to OAuth provider
 * Typically done by client, but backend may initiate
 */
router.get('/auth/oauth/authorize', (req: Request, res: Response) => {
  const authUrl = new URL('https://provider.com/oauth/authorize');
  
  authUrl.searchParams.append('client_id', process.env.OAUTH_CLIENT_ID!);
  authUrl.searchParams.append('redirect_uri', `${process.env.API_URL}/auth/oauth/callback`);
  authUrl.searchParams.append('response_type', 'code');
  authUrl.searchParams.append('scope', 'openid email profile');
  authUrl.searchParams.append('state', generateRandomState());  // Prevent CSRF
  
  res.redirect(authUrl.toString());
});

/**
 * Step 2: Handle OAuth callback
 */
router.get('/auth/oauth/callback', async (req: Request, res: Response) => {
  const { code, state } = req.query;

  // Verify state parameter
  if (!verifyState(state as string)) {
    return res.status(400).json({ error: "Invalid state parameter" });
  }

  try {
    // Exchange code for token
    const tokenResponse = await axios.post(
      'https://provider.com/oauth/token',
      {
        grant_type: 'authorization_code',
        code,
        client_id: process.env.OAUTH_CLIENT_ID,
        client_secret: process.env.OAUTH_CLIENT_SECRET,  // NEVER expose
        redirect_uri: `${process.env.API_URL}/auth/oauth/callback`
      }
    );

    const { access_token, id_token } = tokenResponse.data;

    // Get user info from provider
    const userResponse = await axios.get(
      'https://provider.com/oauth/userinfo',
      {
        headers: { Authorization: `Bearer ${access_token}` }
      }
    );

    // Create or update local user
    const user = await findOrCreateUser(userResponse.data);

    // Generate local tokens
    const jwtAccessToken = tokenManager.generateAccessToken(user.id, user.role);
    const jwtRefreshToken = tokenManager.generateRefreshToken(user.id);

    // Set secure cookies and redirect
    CookieManager.setAccessTokenCookie(res, jwtAccessToken);
    CookieManager.setRefreshTokenCookie(res, jwtRefreshToken);

    res.redirect(`${process.env.CLIENT_URL}/dashboard`);
  } catch (error) {
    res.status(500).json({ error: "OAuth authentication failed" });
  }
});
```

## Role-Based Access Control (RBAC)

### 1. Role Definitions

```typescript
interface Role {
  name: string;
  description: string;
  permissions: string[];
}

const ROLES: Record<string, Role> = {
  VIEWER: {
    name: "viewer",
    description: "Read-only access",
    permissions: ["read:posts", "read:comments"]
  },
  CONTRIBUTOR: {
    name: "contributor",
    description: "Can create and edit own content",
    permissions: [
      "read:posts",
      "create:posts",
      "update:own-posts",
      "read:comments",
      "create:comments"
    ]
  },
  MODERATOR: {
    name: "moderator",
    description: "Can moderate user-generated content",
    permissions: [
      ...ROLES.CONTRIBUTOR.permissions,
      "delete:any-posts",
      "delete:any-comments",
      "update:any-posts"
    ]
  },
  ADMIN: {
    name: "admin",
    description: "Full system access",
    permissions: ["*"]  // All permissions
  }
};
```

### 2. Authorization Middleware

```typescript
import { Request, Response, NextFunction } from 'express';

/**
 * Middleware to verify JWT token
 */
export const authenticateToken = (
  req: Request,
  res: Response,
  next: NextFunction
) => {
  const token = req.cookies.accessToken || extractBearerToken(req);

  if (!token) {
    return res.status(401).json({ error: "No authentication token provided" });
  }

  try {
    const decoded = tokenManager.verifyToken(token);
    // Attach decoded token to request
    (req as any).user = decoded;
    next();
  } catch (error) {
    return res.status(401).json({ error: "Invalid or expired token" });
  }
};

/**
 * Middleware to check RBAC permissions
 */
export const authorize = (requiredPermissions: string[]) => {
  return (req: Request, res: Response, next: NextFunction) => {
    const user = (req as any).user;

    if (!user) {
      return res.status(401).json({ error: "User not authenticated" });
    }

    // Get user's role and permissions
    const userRole = ROLES[user.role];
    if (!userRole) {
      return res.status(403).json({ error: "Invalid user role" });
    }

    // Check wildcard (*) permission
    if (userRole.permissions.includes("*")) {
      return next();
    }

    // Check specific permissions
    const hasPermission = requiredPermissions.some(permission =>
      userRole.permissions.includes(permission)
    );

    if (!hasPermission) {
      return res.status(403).json({
        error: "Insufficient permissions",
        required: requiredPermissions,
        provided: userRole.permissions
      });
    }

    next();
  };
};

/**
 * Usage in routes:
 */
router.post(
  '/posts',
  authenticateToken,
  authorize(['create:posts']),
  createPostHandler
);

router.delete(
  '/posts/:id',
  authenticateToken,
  authorize(['delete:any-posts']),
  deletePostHandler
);
```

## Account Security

### 1. Password Hashing

```typescript
import bcrypt from 'bcrypt';

class PasswordManager {
  /**
   * Hash password with bcrypt
   * NEVER store plaintext passwords
   */
  static async hashPassword(password: string): Promise<string> {
    // Cost factor of 12 = ~0.3 seconds per hash (good security/performance balance)
    return bcrypt.hash(password, 12);
  }

  /**
   * Verify password
   */
  static async verifyPassword(password: string, hash: string): Promise<boolean> {
    return bcrypt.compare(password, hash);
  }

  /**
   * Validate password strength
   */
  static validatePasswordStrength(password: string): {
    valid: boolean;
    errors: string[];
  } {
    const errors: string[] = [];

    if (password.length < 12) {
      errors.push("Password must be at least 12 characters");
    }
    if (!/[A-Z]/.test(password)) {
      errors.push("Must contain uppercase letter");
    }
    if (!/[a-z]/.test(password)) {
      errors.push("Must contain lowercase letter");
    }
    if (!/[0-9]/.test(password)) {
      errors.push("Must contain number");
    }
    if (!/[!@#$%^&*()]/.test(password)) {
      errors.push("Must contain special character");
    }

    return {
      valid: errors.length === 0,
      errors
    };
  }
}
```

### 2. Multi-Factor Authentication (MFA)

```typescript
import speakeasy from 'speakeasy';
import QRCode from 'qrcode';

class MFAManager {
  /**
   * Generate TOTP secret for MFA setup
   */
  static generateTOTPSecret(userId: string, email: string) {
    const secret = speakeasy.generateSecret({
      name: `Company App (${email})`,
      issuer: 'Company',
      length: 32
    });

    return {
      secret: secret.base32,
      qrCode: secret.otpauth_url  // For QR code generation
    };
  }

  /**
   * Verify TOTP token
   */
  static verifyTOTPToken(secret: string, token: string): boolean {
    return speakeasy.totp.verify({
      secret,
      encoding: 'base32',
      token,
      window: 2  // Allow 30-second window (±2 * 30 = 60s)
    });
  }

  /**
   * Generate backup codes for account recovery
   */
  static generateBackupCodes(count: number = 10): string[] {
    const codes: string[] = [];
    for (let i = 0; i < count; i++) {
      codes.push(crypto.randomBytes(4).toString('hex').toUpperCase());
    }
    return codes;
  }
}
```

### 3. Session Management

```typescript
interface Session {
  userId: string;
  createdAt: Date;
  expiresAt: Date;
  ipAddress: string;
  userAgent: string;
  lastActivity: Date;
  isActive: boolean;
}

class SessionManager {
  /**
   * Create new session
   */
  static createSession(userId: string, req: Request): Session {
    return {
      userId,
      createdAt: new Date(),
      expiresAt: new Date(Date.now() + 24 * 60 * 60 * 1000), // 24 hours
      ipAddress: req.ip || 'unknown',
      userAgent: req.get('user-agent') || 'unknown',
      lastActivity: new Date(),
      isActive: true
    };
  }

  /**
   * Validate session (prevent session hijacking)
   */
  static validateSession(session: Session, req: Request): boolean {
    // Check if session is expired
    if (session.expiresAt < new Date()) {
      return false;
    }

    // Check if IP changed (possible hijacking)
    if (session.ipAddress !== req.ip) {
      console.warn(`IP mismatch for user ${session.userId}`);
      // Could log suspicious activity
    }

    // Update last activity
    session.lastActivity = new Date();

    return true;
  }

  /**
   * Revoke session
   */
  static revokeSession(session: Session): void {
    session.isActive = false;
  }

  /**
   * Revoke all user sessions (on password change, logout all)
   */
  static revokeAllSessions(userId: string): void {
    // Mark all sessions for user as inactive
    deleteUserSessions(userId);
  }
}
```

## Security Headers

### 1. Express Middleware for Security Headers

```typescript
import helmet from 'helmet';
import express, { Express } from 'express';

export function setupSecurityHeaders(app: Express) {
  // Use helmet for security headers
  app.use(helmet());

  // Additional custom headers
  app.use((req, res, next) => {
    // Prevent clickjacking
    res.setHeader('X-Frame-Options', 'DENY');

    // Prevent MIME sniffing
    res.setHeader('X-Content-Type-Options', 'nosniff');

    // Enable XSS protection
    res.setHeader('X-XSS-Protection', '1; mode=block');

    // Content Security Policy
    res.setHeader(
      'Content-Security-Policy',
      "default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline'"
    );

    // Strict Transport Security (HTTPS only)
    res.setHeader('Strict-Transport-Security', 'max-age=31536000; includeSubDomains');

    // Referrer Policy
    res.setHeader('Referrer-Policy', 'strict-origin-when-cross-origin');

    next();
  });
}
```

## Authentication Flow Summary

```
1. User submits credentials (email/password)
   ↓
2. Server validates credentials and password hash
   ↓
3. Check if MFA is enabled
   ├─ Yes → Send MFA challenge
   └─ No → Proceed to token generation
   ↓
4. Generate JWT access token (short-lived, 1h)
5. Generate refresh token (long-lived, 7d)
   ↓
6. Set tokens in secure httpOnly cookies
   ↓
7. Client makes requests with access token
   ↓
8. On token expiry → Use refresh token to get new access token
   ↓
9. Never keep user logged in beyond token expiry
```

## Logout & Token Revocation

```typescript
/**
 * Logout endpoint
 */
router.post('/auth/logout', authenticateToken, (req: Request, res: Response) => {
  const user = (req as any).user;

  // Revoke refresh token from database
  SessionManager.revokeSession(user.sessionId);

  // Clear cookies
  CookieManager.clearAuthCookies(res);

  // Log the logout
  auditLog(`User logged out: ${user.sub}`);

  res.json({ message: "Logged out successfully" });
});

/**
 * Token rotation on refresh
 */
router.post('/auth/refresh', (req: Request, res: Response) => {
  const refreshToken = req.cookies.refreshToken;

  if (!refreshToken) {
    return res.status(401).json({ error: "No refresh token" });
  }

  try {
    const decoded = tokenManager.verifyToken(refreshToken);
    
    // Generate new access token
    const newAccessToken = tokenManager.generateAccessToken(decoded.sub, decoded.role);
    
    // Rotate refresh token for security
    const newRefreshToken = tokenManager.rotateRefreshToken(refreshToken);

    CookieManager.setAccessTokenCookie(res, newAccessToken);
    CookieManager.setRefreshTokenCookie(res, newRefreshToken);

    res.json({ success: true });
  } catch (error) {
    res.status(401).json({ error: "Invalid refresh token" });
  }
});
```

## Checklist for Identity & Auth Implementation

Before deploying authentication code:

- [ ] JWT tokens never contain sensitive personal data
- [ ] Refresh tokens are httpOnly, secure cookies only
- [ ] Access tokens are short-lived (1-2 hours)
- [ ] Passwords hashed with bcrypt (cost 12+)
- [ ] MFA/TOTP option available
- [ ] Session management implemented
- [ ] RBAC middleware protecting all endpoints
- [ ] CSRF protection enabled (SameSite cookies)
- [ ] XSS protection headers set
- [ ] Logout revokes tokens/sessions
- [ ] Token refresh implemented
- [ ] Account lockout after failed attempts
- [ ] Audit logging for all auth events
- [ ] Rate limiting on auth endpoints
- [ ] Secure password reset flow
- [ ] No sensitive data in error messages
