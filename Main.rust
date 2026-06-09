use axum::{
    extract::State,
    http::StatusCode,
    response::{IntoResponse, Response},
    routing::post,
    Json, Router,
};
use serde::{Deserialize, Serialize};
use std::{
    collections::HashMap,
    sync::{Arc, RwLock},
};
use tracing_subscriber::{layer::SubscriberExt, util::SubscriberInitExt};

// =========================================================================
// 1. Models & State
// =========================================================================

// Request body payload for registering a user
#[derive(Debug, Deserialize)]
struct RegisterRequest {
    username: String,
    email: String,
    password: String, // Note: Production apps should hash this (e.g., using bcrypt or argon2)
}

// Response body payload for a successful registration
#[derive(Debug, Serialize)]
struct UserResponse {
    id: u64,
    username: String,
    email: String,
}

// Internal representation of a User in our "database"
#[derive(Debug, Clone)]
struct User {
    id: u64,
    username: String,
    email: String,
    password_hash: String,
}

// Thread-safe in-memory database state
type Db = Arc<RwLock<HashMap<u64, User>>>;

#[derive(Clone)]
struct AppState {
    db: Db,
}

// =========================================================================
// 2. Custom Error Handling
// =========================================================================

enum ApiError {
    UserAlreadyExists,
    InvalidInput(String),
}

// Convert our custom error into an Axum HTTP Response
impl IntoResponse for ApiError {
    fn into_response(self) -> Response {
        let (status, error_message) = match self {
            ApiError::UserAlreadyExists => (StatusCode::CONFLICT, "User with this email already exists"),
            ApiError::InvalidInput(msg) => (StatusCode::BAD_REQUEST, msg.as_str()),
        };

        let body = Json(serde_json::json!({ "error": error_message }));
        (status, body).into_response()
    }
}

// =========================================================================
// 3. Route Handlers
// =========================================================================

async fn register_user(
    State(state): State<AppState>,
    Json(payload): Json<RegisterRequest>,
) -> Result<(StatusCode, Json<UserResponse>), ApiError> {
    // Basic validation
    if payload.username.trim().is_empty() || payload.email.trim().is_empty() {
        return Err(ApiError::InvalidInput("Username and email cannot be empty".to_string()));
    }
    if payload.password.len() < 6 {
        return Err(ApiError::InvalidInput("Password must be at least 6 characters".to_string()));
    }

    let mut db = state.db.write().unwrap();

    // Check if user already exists by email
    let email_exists = db.values().any(|user| user.email == payload.email);
    if email_exists {
        return Err(ApiError::UserAlreadyExists);
    }

    // Generate a mock sequential ID
    let new_id = (db.len() + 1) as u64;

    let new_user = User {
        id: new_id,
        username: payload.username.clone(),
        email: payload.email.clone(),
        password_hash: payload.password, // In reality, hash this!
    };

    // Save to memory
    db.insert(new_id, new_user);

    // Build the success response
    let response = UserResponse {
        id: new_id,
        username: payload.username,
        email: payload.email,
    };

    Ok((StatusCode::CREATED, Json(response)))
}

// =========================================================================
// 4. Main Entry Point
// =========================================================================

#[tokio::main]
async fn main() {
    // Initialize logging/tracing
    tracing_subscriber::registry()
        .with(tracing_subscriber::fmt::layer())
        .init();

    // Initialize application state
    let state = AppState {
        db: Arc::new(RwLock::new(HashMap::new())),
    };

    // Build routes
    let app = Router::new()
        .route("/api/register", post(register_user))
        .with_state(state);

    // Run the server
    let listener = tokio::net::TcpListener::bind("127.0.0.1:3000").await.unwrap();
    println!("🚀 Server running on http://127.0.0.1:3000");
    
    axum::serve(listener, app).await.unwrap();
}
