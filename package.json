import React, { useState, useEffect } from "react";
import {
  Calendar,
  Instagram,
  Youtube,
  Plus,
  X,
  Edit2,
  Trash2,
  Send,
  Save,
  Clock,
  CheckCircle,
  AlertCircle,
  Filter,
  BarChart3,
  Upload,
  Image,
  Video,
  Settings,
  Key,
} from "lucide-react";

export default function SocialMediaScheduler() {
  const [posts, setPosts] = useState([]);
  const [currentView, setCurrentView] = useState("calendar");
  const [currentMonth, setCurrentMonth] = useState(new Date());
  const [filterPlatform, setFilterPlatform] = useState("all");
  const [showModal, setShowModal] = useState(false);
  const [editingPost, setEditingPost] = useState(null);
  const [showSettings, setShowSettings] = useState(false);
  const [apiCredentials, setApiCredentials] = useState({
    instagram: { accessToken: "", businessAccountId: "", configured: false },
    youtube: { accessToken: "", configured: false },
    tiktok: { accessToken: "", configured: false },
  });
  const [toast, setToast] = useState(null);

  // Load from storage
  useEffect(() => {
    const loadData = async () => {
      try {
        const postsResult = await window.storage.get("social-posts");
        if (postsResult) setPosts(JSON.parse(postsResult.value));

        const credsResult = await window.storage.get("api-credentials");
        if (credsResult) setApiCredentials(JSON.parse(credsResult.value));
      } catch (error) {
        const storedPosts = localStorage.getItem("social-posts");
        const storedCreds = localStorage.getItem("api-credentials");
        if (storedPosts) setPosts(JSON.parse(storedPosts));
        if (storedCreds) setApiCredentials(JSON.parse(storedCreds));
      }
    };
    loadData();
  }, []);

  // Save to storage
  const savePosts = async (newPosts) => {
    setPosts(newPosts);
    try {
      await window.storage.set("social-posts", JSON.stringify(newPosts));
    } catch (error) {
      localStorage.setItem("social-posts", JSON.stringify(newPosts));
    }
  };

  const saveCredentials = async (creds) => {
    setApiCredentials(creds);
    try {
      await window.storage.set("api-credentials", JSON.stringify(creds));
    } catch (error) {
      localStorage.setItem("api-credentials", JSON.stringify(creds));
    }
  };

  const showToast = (message, type = "info") => {
    setToast({ message, type });
    setTimeout(() => setToast(null), 4000);
  };

  const addPost = (post) => {
    const newPost = {
      ...post,
      id: Date.now(),
      status: "scheduled",
      createdAt: new Date().toISOString(),
    };
    savePosts([...posts, newPost]);
    setShowModal(false);
    showToast("Post scheduled successfully!", "success");
  };

  const updatePost = (id, updates) => {
    savePosts(posts.map((p) => (p.id === id ? { ...p, ...updates } : p)));
    setEditingPost(null);
    setShowModal(false);
    showToast("Post updated!", "success");
  };

  const deletePost = (id) => {
    if (confirm("Delete this post?")) {
      savePosts(posts.filter((p) => p.id !== id));
      showToast("Post deleted", "info");
    }
  };

  const publishPost = async (id) => {
    const post = posts.find((p) => p.id === id);
    if (!post) return;

    // Update to publishing status
    updatePost(id, { status: "publishing" });
    showToast("Publishing post...", "info");

    try {
      const results = {};

      for (const platform of post.platforms) {
        if (!apiCredentials[platform].configured) {
          throw new Error(
            `${platform} not configured. Please add API credentials in Settings.`
          );
        }

        switch (platform) {
          case "instagram":
            results[platform] = await publishToInstagram(
              post,
              apiCredentials.instagram
            );
            break;
          case "youtube":
            results[platform] = await publishToYoutube(
              post,
              apiCredentials.youtube
            );
            break;
          case "tiktok":
            results[platform] = await publishToTiktok(
              post,
              apiCredentials.tiktok
            );
            break;
        }
      }

      updatePost(id, {
        status: "published",
        publishedAt: new Date().toISOString(),
        publishResults: results,
      });
      showToast("Post published successfully!", "success");
    } catch (error) {
      updatePost(id, {
        status: "failed",
        error: error.message,
      });
      showToast(`Failed to publish: ${error.message}`, "error");
    }
  };

  // Instagram API Integration
  const publishToInstagram = async (post, credentials) => {
    const { accessToken, businessAccountId } = credentials;

    if (!post.mediaFile) {
      throw new Error("Instagram requires media (image or video)");
    }

    // Step 1: Upload media to a temporary hosting service
    // In production, you'd upload to your own server or CDN
    const mediaUrl = post.mediaFile; // Assuming it's already a URL or base64

    // Step 2: Create media container
    const containerResponse = await fetch(
      `https://graph.facebook.com/v18.0/${businessAccountId}/media`,
      {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({
          image_url: post.mediaType === "image" ? mediaUrl : undefined,
          video_url: post.mediaType === "video" ? mediaUrl : undefined,
          caption: post.caption,
          access_token: accessToken,
        }),
      }
    );

    if (!containerResponse.ok) {
      const error = await containerResponse.json();
      throw new Error(
        `Instagram API error: ${error.error?.message || "Unknown error"}`
      );
    }

    const { id: containerId } = await containerResponse.json();

    // Step 3: For videos, wait for processing
    if (post.mediaType === "video") {
      let processed = false;
      let attempts = 0;

      while (!processed && attempts < 30) {
        await new Promise((resolve) => setTimeout(resolve, 2000));

        const statusResponse = await fetch(
          `https://graph.facebook.com/v18.0/${containerId}?fields=status_code&access_token=${accessToken}`
        );

        const { status_code } = await statusResponse.json();

        if (status_code === "FINISHED") {
          processed = true;
        } else if (status_code === "ERROR") {
          throw new Error("Instagram video processing failed");
        }

        attempts++;
      }

      if (!processed) {
        throw new Error("Instagram video processing timeout");
      }
    }

    // Step 4: Publish the container
    const publishResponse = await fetch(
      `https://graph.facebook.com/v18.0/${businessAccountId}/media_publish`,
      {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({
          creation_id: containerId,
          access_token: accessToken,
        }),
      }
    );

    if (!publishResponse.ok) {
      const error = await publishResponse.json();
      throw new Error(
        `Instagram publish error: ${error.error?.message || "Unknown error"}`
      );
    }

    const result = await publishResponse.json();
    return { success: true, postId: result.id };
  };

  // YouTube API Integration
  const publishToYoutube = async (post, credentials) => {
    const { accessToken } = credentials;

    if (!post.mediaFile || post.mediaType !== "video") {
      throw new Error("YouTube requires a video file");
    }

    // Convert base64 to blob if needed
    const videoBlob = await fetch(post.mediaFile).then((r) => r.blob());

    // Step 1: Initialize resumable upload
    const metadata = {
      snippet: {
        title: post.title,
        description: post.caption,
        tags: post.tags || [],
        categoryId: "22", // People & Blogs
      },
      status: {
        privacyStatus: "public",
        selfDeclaredMadeForKids: false,
      },
    };

    const initResponse = await fetch(
      "https://www.googleapis.com/upload/youtube/v3/videos?uploadType=resumable&part=snippet,status",
      {
        method: "POST",
        headers: {
          Authorization: `Bearer ${accessToken}`,
          "Content-Type": "application/json",
          "X-Upload-Content-Length": videoBlob.size,
          "X-Upload-Content-Type": "video/*",
        },
        body: JSON.stringify(metadata),
      }
    );

    if (!initResponse.ok) {
      const error = await initResponse.json();
      throw new Error(
        `YouTube API error: ${error.error?.message || "Unknown error"}`
      );
    }

    const uploadUrl = initResponse.headers.get("Location");

    // Step 2: Upload video data
    const uploadResponse = await fetch(uploadUrl, {
      method: "PUT",
      headers: {
        "Content-Type": "video/*",
      },
      body: videoBlob,
    });

    if (!uploadResponse.ok) {
      throw new Error("YouTube video upload failed");
    }

    const result = await uploadResponse.json();
    return { success: true, videoId: result.id };
  };

  // TikTok API Integration
  const publishToTiktok = async (post, credentials) => {
    const { accessToken } = credentials;

    if (!post.mediaFile || post.mediaType !== "video") {
      throw new Error("TikTok requires a video file");
    }

    const videoBlob = await fetch(post.mediaFile).then((r) => r.blob());

    // Step 1: Initialize video upload
    const initResponse = await fetch(
      "https://open.tiktokapis.com/v2/post/publish/video/init/",
      {
        method: "POST",
        headers: {
          Authorization: `Bearer ${accessToken}`,
          "Content-Type": "application/json",
        },
        body: JSON.stringify({
          post_info: {
            title: post.title,
            description: post.caption,
            privacy_level: "PUBLIC_TO_EVERYONE",
            disable_duet: false,
            disable_comment: false,
            disable_stitch: false,
          },
          source_info: {
            source: "FILE_UPLOAD",
            video_size: videoBlob.size,
            chunk_size: videoBlob.size,
            total_chunk_count: 1,
          },
        }),
      }
    );

    if (!initResponse.ok) {
      const error = await initResponse.json();
      throw new Error(
        `TikTok API error: ${error.error?.message || "Unknown error"}`
      );
    }

    const {
      data: { publish_id, upload_url },
    } = await initResponse.json();

    // Step 2: Upload video
    await fetch(upload_url, {
      method: "PUT",
      headers: {
        "Content-Type": "video/mp4",
        "Content-Length": videoBlob.size,
      },
      body: videoBlob,
    });

    // Step 3: Check publish status
    let published = false;
    let attempts = 0;

    while (!published && attempts < 30) {
      await new Promise((resolve) => setTimeout(resolve, 2000));

      const statusResponse = await fetch(
        "https://open.tiktokapis.com/v2/post/publish/status/fetch/",
        {
          method: "POST",
          headers: {
            Authorization: `Bearer ${accessToken}`,
            "Content-Type": "application/json",
          },
          body: JSON.stringify({ publish_id }),
        }
      );

      const {
        data: { status },
      } = await statusResponse.json();

      if (status === "PUBLISH_COMPLETE") {
        published = true;
      } else if (status === "FAILED") {
        throw new Error("TikTok publish failed");
      }

      attempts++;
    }

    if (!published) {
      throw new Error("TikTok publish timeout");
    }

    return { success: true, publishId: publish_id };
  };

  const filteredPosts = posts.filter(
    (post) =>
      filterPlatform === "all" || post.platforms.includes(filterPlatform)
  );

  return (
    <div
      style={{
        minHeight: "100vh",
        background: "linear-gradient(135deg, #667eea 0%, #764ba2 100%)",
        fontFamily: '"Work Sans", system-ui, sans-serif',
        padding: "20px",
      }}
    >
      <div style={{ maxWidth: "1400px", margin: "0 auto" }}>
        {/* Header */}
        <Header
          currentView={currentView}
          setCurrentView={setCurrentView}
          setShowModal={setShowModal}
          setEditingPost={setEditingPost}
          setShowSettings={setShowSettings}
        />

        {/* Main Card */}
        <div
          style={{
            background: "rgba(255, 255, 255, 0.98)",
            borderRadius: "24px",
            padding: "32px",
            marginTop: "24px",
            boxShadow: "0 20px 60px rgba(0, 0, 0, 0.3)",
          }}
        >
          {/* Filter Bar */}
          <FilterBar
            filterPlatform={filterPlatform}
            setFilterPlatform={setFilterPlatform}
          />

          {/* Views */}
          {currentView === "calendar" && (
            <CalendarView
              posts={filteredPosts}
              currentMonth={currentMonth}
              setCurrentMonth={setCurrentMonth}
              setEditingPost={(post) => {
                setEditingPost(post);
                setShowModal(true);
              }}
              deletePost={deletePost}
              publishPost={publishPost}
            />
          )}

          {currentView === "list" && (
            <ListView
              posts={filteredPosts}
              setEditingPost={(post) => {
                setEditingPost(post);
                setShowModal(true);
              }}
              deletePost={deletePost}
              publishPost={publishPost}
            />
          )}

          {currentView === "analytics" && <AnalyticsView posts={posts} />}
        </div>

        {/* Post Modal */}
        {showModal && (
          <PostModal
            post={editingPost}
            onSave={
              editingPost ? (data) => updatePost(editingPost.id, data) : addPost
            }
            onClose={() => {
              setShowModal(false);
              setEditingPost(null);
            }}
          />
        )}

        {/* Settings Modal */}
        {showSettings && (
          <SettingsModal
            credentials={apiCredentials}
            onSave={(creds) => {
              saveCredentials(creds);
              showToast("Settings saved!", "success");
              setShowSettings(false);
            }}
            onClose={() => setShowSettings(false)}
          />
        )}

        {/* Toast Notification */}
        {toast && (
          <Toast
            message={toast.message}
            type={toast.type}
            onClose={() => setToast(null)}
          />
        )}
      </div>
    </div>
  );
}

function Header({
  currentView,
  setCurrentView,
  setShowModal,
  setEditingPost,
  setShowSettings,
}) {
  return (
    <div
      style={{
        display: "flex",
        justifyContent: "space-between",
        alignItems: "center",
        flexWrap: "wrap",
        gap: "16px",
      }}
    >
      <div>
        <h1
          style={{
            fontSize: "42px",
            fontWeight: "800",
            color: "white",
            margin: "0 0 8px 0",
            textShadow: "0 2px 20px rgba(0,0,0,0.3)",
          }}
        >
          Social Scheduler
        </h1>
        <p
          style={{
            fontSize: "16px",
            color: "rgba(255, 255, 255, 0.9)",
            margin: 0,
          }}
        >
          Schedule posts to Instagram, YouTube & TikTok
        </p>
      </div>

      <div style={{ display: "flex", gap: "12px", flexWrap: "wrap" }}>
        <NavButton
          active={currentView === "calendar"}
          onClick={() => setCurrentView("calendar")}
          icon={<Calendar size={18} />}
        >
          Calendar
        </NavButton>
        <NavButton
          active={currentView === "list"}
          onClick={() => setCurrentView("list")}
          icon={<BarChart3 size={18} />}
        >
          Posts
        </NavButton>
        <NavButton
          active={currentView === "analytics"}
          onClick={() => setCurrentView("analytics")}
          icon={<BarChart3 size={18} />}
        >
          Analytics
        </NavButton>
        <NavButton
          active={false}
          onClick={() => setShowSettings(true)}
          icon={<Settings size={18} />}
        >
          Settings
        </NavButton>

        <button
          onClick={() => {
            setEditingPost(null);
            setShowModal(true);
          }}
          style={{
            padding: "12px 24px",
            background: "linear-gradient(135deg, #f093fb 0%, #f5576c 100%)",
            color: "white",
            border: "none",
            borderRadius: "12px",
            fontSize: "14px",
            fontWeight: "700",
            cursor: "pointer",
            display: "flex",
            alignItems: "center",
            gap: "8px",
            boxShadow: "0 4px 20px rgba(245, 87, 108, 0.4)",
          }}
        >
          <Plus size={18} />
          New Post
        </button>
      </div>
    </div>
  );
}

function NavButton({ active, onClick, icon, children }) {
  return (
    <button
      onClick={onClick}
      style={{
        padding: "12px 20px",
        background: active
          ? "rgba(255, 255, 255, 0.95)"
          : "rgba(255, 255, 255, 0.15)",
        color: active ? "#667eea" : "white",
        border: active
          ? "2px solid rgba(102, 126, 234, 0.3)"
          : "2px solid transparent",
        borderRadius: "12px",
        fontSize: "14px",
        fontWeight: "600",
        cursor: "pointer",
        display: "flex",
        alignItems: "center",
        gap: "8px",
        transition: "all 0.3s ease",
      }}
    >
      {icon}
      {children}
    </button>
  );
}

function FilterBar({ filterPlatform, setFilterPlatform }) {
  const platforms = [
    { id: "all", name: "All Platforms" },
    { id: "instagram", name: "Instagram", icon: <Instagram size={16} /> },
    { id: "youtube", name: "YouTube", icon: <Youtube size={16} /> },
    { id: "tiktok", name: "TikTok", icon: "🎵" },
  ];

  return (
    <div
      style={{
        display: "flex",
        gap: "12px",
        marginBottom: "24px",
        padding: "16px",
        background: "linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%)",
        borderRadius: "16px",
        flexWrap: "wrap",
      }}
    >
      <div
        style={{
          display: "flex",
          alignItems: "center",
          gap: "8px",
          color: "#5a67d8",
          fontWeight: "600",
        }}
      >
        <Filter size={18} />
        Filter:
      </div>
      {platforms.map((p) => (
        <button
          key={p.id}
          onClick={() => setFilterPlatform(p.id)}
          style={{
            padding: "8px 16px",
            background: filterPlatform === p.id ? "#667eea" : "white",
            color: filterPlatform === p.id ? "white" : "#4a5568",
            border: "none",
            borderRadius: "10px",
            fontSize: "13px",
            fontWeight: "600",
            cursor: "pointer",
            display: "flex",
            alignItems: "center",
            gap: "6px",
          }}
        >
          {p.icon}
          {p.name}
        </button>
      ))}
    </div>
  );
}

function CalendarView({
  posts,
  currentMonth,
  setCurrentMonth,
  setEditingPost,
  deletePost,
  publishPost,
}) {
  const year = currentMonth.getFullYear();
  const month = currentMonth.getMonth();
  const firstDay = new Date(year, month, 1).getDay();
  const daysInMonth = new Date(year, month + 1, 0).getDate();

  const days = [];
  for (let i = 0; i < firstDay; i++) days.push(null);
  for (let day = 1; day <= daysInMonth; day++) {
    days.push(new Date(year, month, day));
  }

  const getPostsForDate = (date) => {
    if (!date) return [];
    return posts.filter((post) => {
      const postDate = new Date(post.scheduledDate);
      return postDate.toDateString() === date.toDateString();
    });
  };

  return (
    <div>
      <div
        style={{
          display: "flex",
          justifyContent: "space-between",
          alignItems: "center",
          marginBottom: "24px",
          padding: "20px",
          background: "linear-gradient(135deg, #667eea 0%, #764ba2 100%)",
          borderRadius: "16px",
          color: "white",
        }}
      >
        <button
          onClick={() => setCurrentMonth(new Date(year, month - 1))}
          style={{
            padding: "10px 20px",
            background: "rgba(255, 255, 255, 0.2)",
            color: "white",
            border: "none",
            borderRadius: "10px",
            cursor: "pointer",
            fontWeight: "600",
          }}
        >
          ← Previous
        </button>

        <h2 style={{ fontSize: "28px", fontWeight: "700", margin: 0 }}>
          {currentMonth.toLocaleDateString("en-US", {
            month: "long",
            year: "numeric",
          })}
        </h2>

        <button
          onClick={() => setCurrentMonth(new Date(year, month + 1))}
          style={{
            padding: "10px 20px",
            background: "rgba(255, 255, 255, 0.2)",
            color: "white",
            border: "none",
            borderRadius: "10px",
            cursor: "pointer",
            fontWeight: "600",
          }}
        >
          Next →
        </button>
      </div>

      <div
        style={{
          display: "grid",
          gridTemplateColumns: "repeat(7, 1fr)",
          gap: "2px",
          background: "#e2e8f0",
          borderRadius: "12px",
          overflow: "hidden",
        }}
      >
        {["Sun", "Mon", "Tue", "Wed", "Thu", "Fri", "Sat"].map((day) => (
          <div
            key={day}
            style={{
              padding: "12px",
              background: "#4c51bf",
              color: "white",
              textAlign: "center",
              fontWeight: "700",
              fontSize: "14px",
            }}
          >
            {day}
          </div>
        ))}

        {days.map((date, index) => {
          const dayPosts = date ? getPostsForDate(date) : [];
          const isToday =
            date && date.toDateString() === new Date().toDateString();

          return (
            <div
              key={index}
              style={{
                minHeight: "120px",
                padding: "8px",
                background: date ? "white" : "#f7fafc",
                position: "relative",
              }}
            >
              {date && (
                <>
                  <div
                    style={{
                      fontSize: "16px",
                      fontWeight: "700",
                      color: isToday ? "#667eea" : "#2d3748",
                      marginBottom: "8px",
                      display: "flex",
                      alignItems: "center",
                      justifyContent: "space-between",
                    }}
                  >
                    {date.getDate()}
                    {isToday && (
                      <span
                        style={{
                          width: "8px",
                          height: "8px",
                          background: "#667eea",
                          borderRadius: "50%",
                        }}
                      />
                    )}
                  </div>

                  {dayPosts.slice(0, 3).map((post) => (
                    <div
                      key={post.id}
                      onClick={() => setEditingPost(post)}
                      style={{
                        padding: "6px 8px",
                        background:
                          post.status === "published"
                            ? "rgba(16, 185, 129, 0.2)"
                            : post.status === "failed"
                            ? "rgba(239, 68, 68, 0.2)"
                            : "rgba(251, 191, 36, 0.2)",
                        borderLeft: `3px solid ${
                          post.status === "published"
                            ? "#10b981"
                            : post.status === "failed"
                            ? "#ef4444"
                            : "#fbbf24"
                        }`,
                        borderRadius: "6px",
                        marginBottom: "4px",
                        fontSize: "11px",
                        cursor: "pointer",
                      }}
                    >
                      <div
                        style={{
                          fontWeight: "600",
                          overflow: "hidden",
                          textOverflow: "ellipsis",
                          whiteSpace: "nowrap",
                        }}
                      >
                        {post.title}
                      </div>
                    </div>
                  ))}

                  {dayPosts.length > 3 && (
                    <div
                      style={{
                        fontSize: "11px",
                        color: "#718096",
                        marginTop: "4px",
                        fontWeight: "600",
                      }}
                    >
                      +{dayPosts.length - 3} more
                    </div>
                  )}
                </>
              )}
            </div>
          );
        })}
      </div>
    </div>
  );
}

function ListView({ posts, setEditingPost, deletePost, publishPost }) {
  const sortedPosts = [...posts].sort(
    (a, b) => new Date(a.scheduledDate) - new Date(b.scheduledDate)
  );

  if (posts.length === 0) {
    return (
      <div
        style={{ textAlign: "center", padding: "60px 20px", color: "#718096" }}
      >
        <Calendar size={64} style={{ margin: "0 auto 16px", opacity: 0.3 }} />
        <h3
          style={{
            fontSize: "20px",
            fontWeight: "600",
            marginBottom: "8px",
            color: "#2d3748",
          }}
        >
          No posts scheduled yet
        </h3>
        <p>Click "New Post" to create your first social media post</p>
      </div>
    );
  }

  return (
    <div style={{ display: "flex", flexDirection: "column", gap: "12px" }}>
      {sortedPosts.map((post) => (
        <PostCard
          key={post.id}
          post={post}
          onEdit={setEditingPost}
          onDelete={deletePost}
          onPublish={publishPost}
        />
      ))}
    </div>
  );
}

function PostCard({ post, onEdit, onDelete, onPublish }) {
  const statusConfig = {
    scheduled: {
      color: "#fbbf24",
      label: "Scheduled",
      icon: <Clock size={16} />,
    },
    published: {
      color: "#10b981",
      label: "Published",
      icon: <CheckCircle size={16} />,
    },
    failed: {
      color: "#ef4444",
      label: "Failed",
      icon: <AlertCircle size={16} />,
    },
    publishing: {
      color: "#3b82f6",
      label: "Publishing...",
      icon: <Clock size={16} />,
    },
  };

  const status = statusConfig[post.status];

  return (
    <div
      style={{
        padding: "20px",
        background: "white",
        borderRadius: "16px",
        border: "2px solid #e2e8f0",
        transition: "all 0.3s ease",
      }}
    >
      <div style={{ display: "flex", gap: "20px", flexWrap: "wrap" }}>
        {post.mediaPreview && (
          <div
            style={{
              width: "120px",
              height: "120px",
              borderRadius: "12px",
              overflow: "hidden",
              flexShrink: 0,
              background: "#f7fafc",
            }}
          >
            <img
              src={post.mediaPreview}
              alt="Media preview"
              style={{
                width: "100%",
                height: "100%",
                objectFit: "cover",
              }}
            />
          </div>
        )}

        <div style={{ flex: 1 }}>
          <div
            style={{
              display: "flex",
              justifyContent: "space-between",
              alignItems: "start",
              marginBottom: "12px",
              flexWrap: "wrap",
              gap: "12px",
            }}
          >
            <div style={{ flex: 1 }}>
              <h3
                style={{
                  fontSize: "18px",
                  fontWeight: "700",
                  color: "#2d3748",
                  margin: "0 0 8px 0",
                }}
              >
                {post.title}
              </h3>

              <div
                style={{
                  display: "flex",
                  gap: "12px",
                  alignItems: "center",
                  flexWrap: "wrap",
                }}
              >
                {post.platforms.map((platform) => (
                  <span
                    key={platform}
                    style={{
                      padding: "4px 10px",
                      background: "#f7fafc",
                      borderRadius: "8px",
                      fontSize: "12px",
                      fontWeight: "600",
                      textTransform: "capitalize",
                    }}
                  >
                    {platform}
                  </span>
                ))}

                <div
                  style={{
                    display: "flex",
                    alignItems: "center",
                    gap: "6px",
                    color: status.color,
                    fontSize: "13px",
                    fontWeight: "600",
                  }}
                >
                  {status.icon}
                  {status.label}
                </div>

                <div
                  style={{
                    color: "#718096",
                    fontSize: "13px",
                    fontWeight: "500",
                  }}
                >
                  {new Date(post.scheduledDate).toLocaleString("en-US", {
                    month: "short",
                    day: "numeric",
                    hour: "numeric",
                    minute: "2-digit",
                  })}
                </div>

                {post.mediaType && (
                  <div
                    style={{
                      display: "flex",
                      alignItems: "center",
                      gap: "4px",
                      color: "#718096",
                      fontSize: "12px",
                    }}
                  >
                    {post.mediaType === "image" ? (
                      <Image size={14} />
                    ) : (
                      <Video size={14} />
                    )}
                    {post.mediaType}
                  </div>
                )}
              </div>
            </div>

            <div style={{ display: "flex", gap: "8px", flexWrap: "wrap" }}>
              {post.status === "scheduled" && (
                <button
                  onClick={() => onPublish(post.id)}
                  style={{
                    padding: "8px 16px",
                    background: "#10b981",
                    color: "white",
                    border: "none",
                    borderRadius: "8px",
                    fontSize: "13px",
                    fontWeight: "600",
                    cursor: "pointer",
                    display: "flex",
                    alignItems: "center",
                    gap: "6px",
                  }}
                >
                  <Send size={14} />
                  Publish
                </button>
              )}

              <button
                onClick={() => onEdit(post)}
                style={{
                  padding: "8px 16px",
                  background: "#3b82f6",
                  color: "white",
                  border: "none",
                  borderRadius: "8px",
                  fontSize: "13px",
                  fontWeight: "600",
                  cursor: "pointer",
                  display: "flex",
                  alignItems: "center",
                  gap: "6px",
                }}
              >
                <Edit2 size={14} />
                Edit
              </button>

              <button
                onClick={() => onDelete(post.id)}
                style={{
                  padding: "8px 16px",
                  background: "#ef4444",
                  color: "white",
                  border: "none",
                  borderRadius: "8px",
                  fontSize: "13px",
                  fontWeight: "600",
                  cursor: "pointer",
                  display: "flex",
                  alignItems: "center",
                  gap: "6px",
                }}
              >
                <Trash2 size={14} />
                Delete
              </button>
            </div>
          </div>

          <p
            style={{
              color: "#4a5568",
              fontSize: "14px",
              lineHeight: "1.6",
              margin: 0,
            }}
          >
            {post.caption}
          </p>

          {post.error && (
            <div
              style={{
                marginTop: "12px",
                padding: "12px",
                background: "#fee2e2",
                border: "1px solid #ef4444",
                borderRadius: "8px",
                fontSize: "13px",
                color: "#991b1b",
              }}
            >
              <strong>Error:</strong> {post.error}
            </div>
          )}
        </div>
      </div>
    </div>
  );
}

function AnalyticsView({ posts }) {
  const stats = {
    total: posts.length,
    scheduled: posts.filter((p) => p.status === "scheduled").length,
    published: posts.filter((p) => p.status === "published").length,
    failed: posts.filter((p) => p.status === "failed").length,
  };

  const platformCounts = posts.reduce((acc, post) => {
    post.platforms.forEach((platform) => {
      acc[platform] = (acc[platform] || 0) + 1;
    });
    return acc;
  }, {});

  return (
    <div>
      <h2
        style={{
          fontSize: "24px",
          fontWeight: "700",
          color: "#2d3748",
          marginBottom: "24px",
        }}
      >
        Content Analytics
      </h2>

      <div
        style={{
          display: "grid",
          gridTemplateColumns: "repeat(auto-fit, minmax(200px, 1fr))",
          gap: "16px",
          marginBottom: "32px",
        }}
      >
        <StatCard title="Total Posts" value={stats.total} color="#667eea" />
        <StatCard title="Scheduled" value={stats.scheduled} color="#fbbf24" />
        <StatCard title="Published" value={stats.published} color="#10b981" />
        <StatCard title="Failed" value={stats.failed} color="#ef4444" />
      </div>

      <div
        style={{
          padding: "24px",
          background: "linear-gradient(135deg, #667eea 0%, #764ba2 100%)",
          borderRadius: "16px",
          color: "white",
        }}
      >
        <h3
          style={{ fontSize: "20px", fontWeight: "700", marginBottom: "16px" }}
        >
          Posts by Platform
        </h3>

        <div
          style={{
            display: "grid",
            gridTemplateColumns: "repeat(auto-fit, minmax(150px, 1fr))",
            gap: "16px",
          }}
        >
          {Object.entries(platformCounts).map(([platform, count]) => (
            <div
              key={platform}
              style={{
                padding: "16px",
                background: "rgba(255, 255, 255, 0.15)",
                borderRadius: "12px",
              }}
            >
              <div
                style={{
                  fontSize: "14px",
                  fontWeight: "600",
                  marginBottom: "8px",
                  textTransform: "capitalize",
                }}
              >
                {platform}
              </div>
              <div style={{ fontSize: "32px", fontWeight: "800" }}>{count}</div>
            </div>
          ))}
        </div>
      </div>
    </div>
  );
}

function StatCard({ title, value, color }) {
  return (
    <div
      style={{
        padding: "20px",
        background: "white",
        borderRadius: "16px",
        border: "2px solid #e2e8f0",
      }}
    >
      <span style={{ fontSize: "14px", fontWeight: "600", color: "#718096" }}>
        {title}
      </span>
      <div
        style={{
          fontSize: "36px",
          fontWeight: "800",
          color: "#2d3748",
          marginTop: "12px",
        }}
      >
        {value}
      </div>
    </div>
  );
}

function PostModal({ post, onSave, onClose }) {
  const [formData, setFormData] = useState({
    title: post?.title || "",
    caption: post?.caption || "",
    platforms: post?.platforms || [],
    scheduledDate: post?.scheduledDate || new Date().toISOString().slice(0, 16),
    mediaFile: post?.mediaFile || null,
    mediaPreview: post?.mediaPreview || null,
    mediaType: post?.mediaType || "image",
  });
  const [uploading, setUploading] = useState(false);

  const handleFileUpload = (e) => {
    const file = e.target.files[0];
    if (!file) return;

    setUploading(true);

    // Determine media type
    const mediaType = file.type.startsWith("image/") ? "image" : "video";

    // Create preview
    const reader = new FileReader();
    reader.onload = (event) => {
      setFormData({
        ...formData,
        mediaFile: event.target.result,
        mediaPreview: event.target.result,
        mediaType,
      });
      setUploading(false);
    };
    reader.readAsDataURL(file);
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    if (formData.platforms.length === 0) {
      alert("Please select at least one platform");
      return;
    }
    if (!formData.mediaFile) {
      alert("Please upload media (image or video)");
      return;
    }
    onSave(formData);
  };

  const togglePlatform = (platform) => {
    setFormData((prev) => ({
      ...prev,
      platforms: prev.platforms.includes(platform)
        ? prev.platforms.filter((p) => p !== platform)
        : [...prev.platforms, platform],
    }));
  };

  return (
    <div
      onClick={onClose}
      style={{
        position: "fixed",
        top: 0,
        left: 0,
        right: 0,
        bottom: 0,
        background: "rgba(0, 0, 0, 0.5)",
        display: "flex",
        alignItems: "center",
        justifyContent: "center",
        zIndex: 1000,
        padding: "20px",
        backdropFilter: "blur(4px)",
      }}
    >
      <div
        onClick={(e) => e.stopPropagation()}
        style={{
          background: "white",
          borderRadius: "24px",
          padding: "32px",
          maxWidth: "600px",
          width: "100%",
          maxHeight: "90vh",
          overflow: "auto",
        }}
      >
        <div
          style={{
            display: "flex",
            justifyContent: "space-between",
            alignItems: "center",
            marginBottom: "24px",
          }}
        >
          <h2 style={{ fontSize: "24px", fontWeight: "700", margin: 0 }}>
            {post ? "Edit Post" : "Create New Post"}
          </h2>
          <button
            onClick={onClose}
            style={{
              padding: "8px",
              background: "#f7fafc",
              border: "none",
              borderRadius: "10px",
              cursor: "pointer",
            }}
          >
            <X size={20} />
          </button>
        </div>

        <form
          onSubmit={handleSubmit}
          style={{ display: "flex", flexDirection: "column", gap: "20px" }}
        >
          <div>
            <label
              style={{
                display: "block",
                fontSize: "14px",
                fontWeight: "600",
                marginBottom: "8px",
              }}
            >
              Post Title
            </label>
            <input
              type="text"
              value={formData.title}
              onChange={(e) =>
                setFormData({ ...formData, title: e.target.value })
              }
              placeholder="Enter a catchy title..."
              required
              style={{
                width: "100%",
                padding: "12px",
                border: "2px solid #e2e8f0",
                borderRadius: "10px",
                fontSize: "14px",
              }}
            />
          </div>

          <div>
            <label
              style={{
                display: "block",
                fontSize: "14px",
                fontWeight: "600",
                marginBottom: "8px",
              }}
            >
              Caption
            </label>
            <textarea
              value={formData.caption}
              onChange={(e) =>
                setFormData({ ...formData, caption: e.target.value })
              }
              placeholder="Write your caption here..."
              required
              rows={4}
              style={{
                width: "100%",
                padding: "12px",
                border: "2px solid #e2e8f0",
                borderRadius: "10px",
                fontSize: "14px",
                resize: "vertical",
              }}
            />
          </div>

          <div>
            <label
              style={{
                display: "block",
                fontSize: "14px",
                fontWeight: "600",
                marginBottom: "8px",
              }}
            >
              Upload Media (Image or Video)
            </label>

            <div
              style={{
                border: "2px dashed #e2e8f0",
                borderRadius: "12px",
                padding: "24px",
                textAlign: "center",
                cursor: "pointer",
                transition: "all 0.3s ease",
                background: formData.mediaPreview ? "#f7fafc" : "white",
              }}
              onClick={() => document.getElementById("fileInput").click()}
            >
              <input
                id="fileInput"
                type="file"
                accept="image/*,video/*"
                onChange={handleFileUpload}
                style={{ display: "none" }}
              />

              {uploading ? (
                <div style={{ color: "#667eea", fontWeight: "600" }}>
                  Uploading...
                </div>
              ) : formData.mediaPreview ? (
                <div>
                  {formData.mediaType === "image" ? (
                    <img
                      src={formData.mediaPreview}
                      alt="Preview"
                      style={{
                        maxWidth: "100%",
                        maxHeight: "200px",
                        borderRadius: "8px",
                        marginBottom: "12px",
                      }}
                    />
                  ) : (
                    <video
                      src={formData.mediaPreview}
                      style={{
                        maxWidth: "100%",
                        maxHeight: "200px",
                        borderRadius: "8px",
                        marginBottom: "12px",
                      }}
                      controls
                    />
                  )}
                  <div
                    style={{
                      fontSize: "13px",
                      color: "#718096",
                      marginTop: "8px",
                    }}
                  >
                    Click to change {formData.mediaType}
                  </div>
                </div>
              ) : (
                <div>
                  <Upload
                    size={48}
                    style={{ margin: "0 auto 12px", color: "#cbd5e0" }}
                  />
                  <div
                    style={{
                      fontSize: "14px",
                      fontWeight: "600",
                      color: "#4a5568",
                      marginBottom: "4px",
                    }}
                  >
                    Click to upload or drag and drop
                  </div>
                  <div style={{ fontSize: "13px", color: "#718096" }}>
                    JPG, PNG, MP4, MOV (max 100MB)
                  </div>
                </div>
              )}
            </div>
          </div>

          <div>
            <label
              style={{
                display: "block",
                fontSize: "14px",
                fontWeight: "600",
                marginBottom: "8px",
              }}
            >
              Select Platforms
            </label>
            <div style={{ display: "flex", gap: "12px", flexWrap: "wrap" }}>
              {["instagram", "youtube", "tiktok"].map((platform) => (
                <button
                  key={platform}
                  type="button"
                  onClick={() => togglePlatform(platform)}
                  style={{
                    padding: "10px 16px",
                    background: formData.platforms.includes(platform)
                      ? "#667eea"
                      : "#f7fafc",
                    color: formData.platforms.includes(platform)
                      ? "white"
                      : "#4a5568",
                    border: "none",
                    borderRadius: "10px",
                    fontSize: "14px",
                    fontWeight: "600",
                    cursor: "pointer",
                    textTransform: "capitalize",
                  }}
                >
                  {platform}
                </button>
              ))}
            </div>
          </div>

          <div>
            <label
              style={{
                display: "block",
                fontSize: "14px",
                fontWeight: "600",
                marginBottom: "8px",
              }}
            >
              Schedule Date & Time
            </label>
            <input
              type="datetime-local"
              value={formData.scheduledDate}
              onChange={(e) =>
                setFormData({ ...formData, scheduledDate: e.target.value })
              }
              required
              style={{
                width: "100%",
                padding: "12px",
                border: "2px solid #e2e8f0",
                borderRadius: "10px",
                fontSize: "14px",
              }}
            />
          </div>

          <div
            style={{
              display: "flex",
              gap: "12px",
              justifyContent: "flex-end",
              marginTop: "8px",
            }}
          >
            <button
              type="button"
              onClick={onClose}
              style={{
                padding: "12px 24px",
                background: "#f7fafc",
                color: "#4a5568",
                border: "none",
                borderRadius: "12px",
                fontSize: "14px",
                fontWeight: "600",
                cursor: "pointer",
              }}
            >
              Cancel
            </button>

            <button
              type="submit"
              style={{
                padding: "12px 24px",
                background: "linear-gradient(135deg, #667eea 0%, #764ba2 100%)",
                color: "white",
                border: "none",
                borderRadius: "12px",
                fontSize: "14px",
                fontWeight: "700",
                cursor: "pointer",
                display: "flex",
                alignItems: "center",
                gap: "8px",
              }}
            >
              <Save size={18} />
              {post ? "Update Post" : "Schedule Post"}
            </button>
          </div>
        </form>
      </div>
    </div>
  );
}

function SettingsModal({ credentials, onSave, onClose }) {
  const [formData, setFormData] = useState(credentials);

  const handleSubmit = (e) => {
    e.preventDefault();
    onSave(formData);
  };

  const updateCredential = (platform, field, value) => {
    setFormData((prev) => ({
      ...prev,
      [platform]: {
        ...prev[platform],
        [field]: value,
      },
    }));
  };

  const togglePlatform = (platform) => {
    updateCredential(platform, "configured", !formData[platform].configured);
  };

  return (
    <div
      onClick={onClose}
      style={{
        position: "fixed",
        top: 0,
        left: 0,
        right: 0,
        bottom: 0,
        background: "rgba(0, 0, 0, 0.5)",
        display: "flex",
        alignItems: "center",
        justifyContent: "center",
        zIndex: 1000,
        padding: "20px",
        backdropFilter: "blur(4px)",
      }}
    >
      <div
        onClick={(e) => e.stopPropagation()}
        style={{
          background: "white",
          borderRadius: "24px",
          padding: "32px",
          maxWidth: "700px",
          width: "100%",
          maxHeight: "90vh",
          overflow: "auto",
        }}
      >
        <div
          style={{
            display: "flex",
            justifyContent: "space-between",
            alignItems: "center",
            marginBottom: "24px",
          }}
        >
          <h2 style={{ fontSize: "24px", fontWeight: "700", margin: 0 }}>
            API Settings
          </h2>
          <button
            onClick={onClose}
            style={{
              padding: "8px",
              background: "#f7fafc",
              border: "none",
              borderRadius: "10px",
              cursor: "pointer",
            }}
          >
            <X size={20} />
          </button>
        </div>

        <form
          onSubmit={handleSubmit}
          style={{ display: "flex", flexDirection: "column", gap: "24px" }}
        >
          {/* Instagram Settings */}
          <PlatformSettings
            platform="instagram"
            title="Instagram Graph API"
            icon={<Instagram size={24} />}
            credentials={formData.instagram}
            onUpdate={(field, value) =>
              updateCredential("instagram", field, value)
            }
            onToggle={() => togglePlatform("instagram")}
            fields={[
              {
                name: "accessToken",
                label: "Access Token",
                type: "password",
                placeholder: "Enter Instagram access token",
              },
              {
                name: "businessAccountId",
                label: "Business Account ID",
                type: "text",
                placeholder: "Enter Instagram business account ID",
              },
            ]}
            instructions={
              <div>
                <p style={{ marginBottom: "8px" }}>Setup steps:</p>
                <ol
                  style={{
                    marginLeft: "20px",
                    fontSize: "13px",
                    lineHeight: "1.6",
                  }}
                >
                  <li>
                    Create app at{" "}
                    <a
                      href="https://developers.facebook.com"
                      target="_blank"
                      style={{ color: "#667eea" }}
                    >
                      developers.facebook.com
                    </a>
                  </li>
                  <li>Add Instagram Graph API product</li>
                  <li>
                    Generate access token with permissions: instagram_basic,
                    instagram_content_publish
                  </li>
                  <li>
                    Get your Instagram Business Account ID from Page settings
                  </li>
                </ol>
              </div>
            }
          />

          {/* YouTube Settings */}
          <PlatformSettings
            platform="youtube"
            title="YouTube Data API v3"
            icon={<Youtube size={24} />}
            credentials={formData.youtube}
            onUpdate={(field, value) =>
              updateCredential("youtube", field, value)
            }
            onToggle={() => togglePlatform("youtube")}
            fields={[
              {
                name: "accessToken",
                label: "OAuth 2.0 Access Token",
                type: "password",
                placeholder: "Enter YouTube OAuth token",
              },
            ]}
            instructions={
              <div>
                <p style={{ marginBottom: "8px" }}>Setup steps:</p>
                <ol
                  style={{
                    marginLeft: "20px",
                    fontSize: "13px",
                    lineHeight: "1.6",
                  }}
                >
                  <li>
                    Go to{" "}
                    <a
                      href="https://console.cloud.google.com"
                      target="_blank"
                      style={{ color: "#667eea" }}
                    >
                      console.cloud.google.com
                    </a>
                  </li>
                  <li>Create project and enable YouTube Data API v3</li>
                  <li>Create OAuth 2.0 credentials</li>
                  <li>Generate and authorize access token</li>
                </ol>
              </div>
            }
          />

          {/* TikTok Settings */}
          <PlatformSettings
            platform="tiktok"
            title="TikTok Content Posting API"
            icon={<span style={{ fontSize: "24px" }}>🎵</span>}
            credentials={formData.tiktok}
            onUpdate={(field, value) =>
              updateCredential("tiktok", field, value)
            }
            onToggle={() => togglePlatform("tiktok")}
            fields={[
              {
                name: "accessToken",
                label: "Access Token",
                type: "password",
                placeholder: "Enter TikTok access token",
              },
            ]}
            instructions={
              <div>
                <p style={{ marginBottom: "8px" }}>Setup steps:</p>
                <ol
                  style={{
                    marginLeft: "20px",
                    fontSize: "13px",
                    lineHeight: "1.6",
                  }}
                >
                  <li>
                    Register at{" "}
                    <a
                      href="https://developers.tiktok.com"
                      target="_blank"
                      style={{ color: "#667eea" }}
                    >
                      developers.tiktok.com
                    </a>
                  </li>
                  <li>Create app and request Content Posting API access</li>
                  <li>Implement OAuth 2.0 flow</li>
                  <li>
                    Generate access token with video.upload and video.publish
                    scopes
                  </li>
                </ol>
              </div>
            }
          />

          <div
            style={{
              display: "flex",
              gap: "12px",
              justifyContent: "flex-end",
              marginTop: "8px",
            }}
          >
            <button
              type="button"
              onClick={onClose}
              style={{
                padding: "12px 24px",
                background: "#f7fafc",
                color: "#4a5568",
                border: "none",
                borderRadius: "12px",
                fontSize: "14px",
                fontWeight: "600",
                cursor: "pointer",
              }}
            >
              Cancel
            </button>

            <button
              type="submit"
              style={{
                padding: "12px 24px",
                background: "linear-gradient(135deg, #667eea 0%, #764ba2 100%)",
                color: "white",
                border: "none",
                borderRadius: "12px",
                fontSize: "14px",
                fontWeight: "700",
                cursor: "pointer",
                display: "flex",
                alignItems: "center",
                gap: "8px",
              }}
            >
              <Save size={18} />
              Save Settings
            </button>
          </div>
        </form>
      </div>
    </div>
  );
}

function PlatformSettings({
  platform,
  title,
  icon,
  credentials,
  onUpdate,
  onToggle,
  fields,
  instructions,
}) {
  const [showInstructions, setShowInstructions] = useState(false);

  return (
    <div
      style={{
        padding: "20px",
        border: "2px solid #e2e8f0",
        borderRadius: "16px",
        background: "#f7fafc",
      }}
    >
      <div
        style={{
          display: "flex",
          justifyContent: "space-between",
          alignItems: "center",
          marginBottom: "16px",
        }}
      >
        <div style={{ display: "flex", alignItems: "center", gap: "12px" }}>
          {icon}
          <h3 style={{ fontSize: "18px", fontWeight: "700", margin: 0 }}>
            {title}
          </h3>
        </div>

        <div style={{ display: "flex", alignItems: "center", gap: "12px" }}>
          {credentials.configured && (
            <span
              style={{
                padding: "4px 12px",
                background: "#d1fae5",
                color: "#065f46",
                borderRadius: "8px",
                fontSize: "12px",
                fontWeight: "600",
              }}
            >
              ✓ Configured
            </span>
          )}
          <button
            type="button"
            onClick={() => setShowInstructions(!showInstructions)}
            style={{
              padding: "6px 12px",
              background: "white",
              border: "1px solid #e2e8f0",
              borderRadius: "8px",
              fontSize: "12px",
              fontWeight: "600",
              cursor: "pointer",
              color: "#4a5568",
            }}
          >
            {showInstructions ? "Hide" : "Show"} Setup
          </button>
        </div>
      </div>

      {showInstructions && (
        <div
          style={{
            padding: "16px",
            background: "white",
            borderRadius: "12px",
            marginBottom: "16px",
            fontSize: "14px",
            color: "#4a5568",
          }}
        >
          {instructions}
        </div>
      )}

      {fields.map((field) => (
        <div key={field.name} style={{ marginBottom: "12px" }}>
          <label
            style={{
              display: "block",
              fontSize: "13px",
              fontWeight: "600",
              marginBottom: "6px",
              color: "#4a5568",
            }}
          >
            {field.label}
          </label>
          <input
            type={field.type}
            value={credentials[field.name] || ""}
            onChange={(e) => onUpdate(field.name, e.target.value)}
            placeholder={field.placeholder}
            style={{
              width: "100%",
              padding: "10px",
              border: "2px solid #e2e8f0",
              borderRadius: "8px",
              fontSize: "13px",
              background: "white",
            }}
          />
        </div>
      ))}

      <button
        type="button"
        onClick={onToggle}
        style={{
          padding: "8px 16px",
          background: credentials.configured ? "#ef4444" : "#10b981",
          color: "white",
          border: "none",
          borderRadius: "8px",
          fontSize: "13px",
          fontWeight: "600",
          cursor: "pointer",
          marginTop: "8px",
        }}
      >
        {credentials.configured ? "Disable" : "Enable"} {title}
      </button>
    </div>
  );
}

function Toast({ message, type, onClose }) {
  const colors = {
    success: { bg: "#d1fae5", border: "#10b981", text: "#065f46" },
    error: { bg: "#fee2e2", border: "#ef4444", text: "#991b1b" },
    info: { bg: "#dbeafe", border: "#3b82f6", text: "#1e3a8a" },
  };

  const color = colors[type] || colors.info;

  useEffect(() => {
    const timer = setTimeout(onClose, 4000);
    return () => clearTimeout(timer);
  }, [onClose]);

  return (
    <div
      style={{
        position: "fixed",
        bottom: "20px",
        right: "20px",
        padding: "16px 24px",
        background: color.bg,
        border: `2px solid ${color.border}`,
        borderRadius: "12px",
        boxShadow: "0 20px 60px rgba(0, 0, 0, 0.3)",
        zIndex: 2000,
        display: "flex",
        alignItems: "center",
        gap: "12px",
        color: color.text,
        fontWeight: "600",
        fontSize: "14px",
        maxWidth: "400px",
        animation: "slideInRight 0.3s ease-out",
      }}
    >
      {message}
      <button
        onClick={onClose}
        style={{
          background: "none",
          border: "none",
          cursor: "pointer",
          padding: "4px",
          display: "flex",
          color: color.text,
        }}
      >
        <X size={16} />
      </button>
    </div>
  );
}
