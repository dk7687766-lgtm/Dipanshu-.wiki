Welcome to the Dipanshu- wiki!
import React, { useState, useEffect, useCallback } from 'react';
import { initializeApp } from 'firebase/app';
import { 
    getAuth, 
    signInAnonymously, 
    signInWithCustomToken,
    onAuthStateChanged 
} from 'firebase/auth';
import { 
    getFirestore, 
    collection, 
    addDoc, 
    query, 
    onSnapshot, 
    serverTimestamp,
    doc,
    getDoc,
    setDoc,
    setLogLevel
} from 'firebase/firestore';
import { Send, Link, Plus, Youtube, User, Loader2, ArrowRight } from 'lucide-react';

// --- Global Firebase Variables (Canvas Environment Se Milenge) ---
const appId = typeof __app_id !== 'undefined' ? __app_id : 'creator-hub-app';
const firebaseConfig = JSON.parse(typeof __firebase_config !== 'undefined' ? __firebase_config : '{}');
const initialAuthToken = typeof __initial_auth_token !== 'undefined' ? __initial_auth_token : null;
// ---

// Initialize Firebase 
const app = initializeApp(firebaseConfig);
const db = getFirestore(app);
const auth = getAuth(app);
setLogLevel('Debug');

// Utility function to extract YouTube Video ID
const getYoutubeVideoId = (url) => {
    let match = url.match(/(?:youtu\.be\/|youtube\.com\/(?:embed\/|v\/|watch\?v=|watch\?.+&v=))([^&?]{11})/);
    return match && match[1] ? match[1] : null;
};

// --- YouTube Logo Component ---
const YoutubeLogo = ({ className = "w-8 h-8" }) => (
    <svg className={`${className} text-red-600`} fill="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
        <path d="M19.615 3.107A3.185 3.185 0 0 0 17.485 1.7L15 1.7H9c-1.38 0-2.072 0.322-2.836 1.407C5.4 4.09 5.093 5.488 5.093 7.24V16.76c0 1.752.307 3.15.867 4.133.764 1.085 1.456 1.407 2.836 1.407h6c1.38 0 2.072-.322 2.836-1.407.56-.983.867-2.38.867-4.133V7.24c0-1.752-.307-3.15-.867-4.133ZM10 16.5V7.5L16 12l-6 4.5Z"/>
    </svg>
);

// --- Welcome Banner Component (Animation Effect) ---
const WelcomeBanner = ({ onClose }) => {
    return (
        <div className="fixed inset-0 bg-red-600 bg-opacity-95 z-50 flex items-center justify-center p-4 animate-fadeIn">
            <div className="text-center p-8 bg-white rounded-2xl shadow-2xl transform transition-all duration-700 ease-out scale-100 animate-slideUp">
                <YoutubeLogo className="w-16 h-16 mx-auto mb-4" />
                <h2 className="text-3xl font-extrabold text-gray-900 mb-2">Welcome Creators!</h2>
                <p className="text-xl text-gray-700 mb-6">Aapka Community Hub mein swagat hai.</p>
                <button
                    onClick={onClose}
                    className="px-6 py-3 bg-red-600 text-white font-bold rounded-full shadow-lg hover:bg-red-700 transition duration-300 transform hover:scale-105"
                >
                    Hub Shuru Karein <ArrowRight className="w-4 h-4 ml-2 inline-block" />
                </button>
            </div>
        </div>
    );
};


// --- Post Card Component ---
const PostCard = React.memo(({ post, onOfficialUrlClick }) => {
    const videoId = getYoutubeVideoId(post.videoUrl);
    const shortUserId = post.creatorId ? post.creatorId.substring(0, 8) : 'Unknown';

    if (!videoId) {
        return (
            <div className="p-4 bg-red-100 rounded-xl shadow-lg border-l-4 border-red-500">
                <p className="text-red-700 font-semibold">Invalid Link: {post.title}</p>
            </div>
        );
    }

    return (
        <div className="bg-white rounded-xl shadow-xl overflow-hidden transition-all duration-300 hover:shadow-2xl hover:scale-[1.02] border border-gray-200">
            <div className="aspect-video bg-gray-900">
                <iframe
                    className="w-full h-full"
                    src={`https://www.youtube.com/embed/${videoId}?rel=0`}
                    title={post.title}
                    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
                    allowFullScreen
                ></iframe>
            </div>
            
            <div className="p-5">
                <h3 className="text-xl font-bold text-gray-900 mb-2 leading-snug">{post.title}</h3>
                <p className="text-sm text-gray-600 mb-4 line-clamp-3">{post.description}</p>
                
                <div className="flex items-center justify-between pt-3 border-t border-gray-100">
                    <div className="flex items-center text-xs font-medium text-gray-500">
                        <User className="w-3 h-3 mr-1 text-blue-500" />
                        <span title={post.creatorId}>Creator ID: {shortUserId}...</span>
                    </div>

                    {post.officialChannelUrl && (
                        <button
                            onClick={() => onOfficialUrlClick(post.officialChannelUrl)}
                            className="flex items-center space-x-1.5 px-3 py-1.5 bg-red-600 text-white font-semibold rounded-full shadow-md shadow-red-300/50 hover:bg-red-700 transition duration-150 focus:outline-none focus:ring-4 focus:ring-red-300 text-xs"
                            title="Official YouTube Channel Par Jaakar Subscribe Karein"
                        >
                            <Youtube className="w-4 h-4" />
                            <span>Subscribe</span>
                        </button>
                    )}
                </div>
            </div>
        </div>
    );
});

// --- Main Application Component ---
const App = () => {
    const [userId, setUserId] = useState(null);
    const [isAuthReady, setIsAuthReady] = useState(false);
    const [posts, setPosts] = useState([]);
    const [showModal, setShowModal] = useState(false);
    const [isLoading, setIsLoading] = useState(true);
    const [showWelcome, setShowWelcome] = useState(true); // New state for welcome screen

    const [postTitle, setPostTitle] = useState('');
    const [postDescription, setPostDescription] = useState('');
    const [postVideoUrl, setPostVideoUrl] = useState('');
    const [userOfficialUrl, setUserOfficialUrl] = useState('');
    const [isPosting, setIsPosting] = useState(false);
    const [error, setError] = useState(null);

    // --- Firebase Initialization and Auth ---
    useEffect(() => {
        const unsubscribeAuth = onAuthStateChanged(auth, async (user) => {
            if (user) {
                setUserId(user.uid);
                await loadUserProfile(user.uid);
            } else {
                await handleSignIn();
            }
            setIsAuthReady(true);
            setIsLoading(false);
        });

        return () => {
            if (unsubscribeAuth) unsubscribeAuth();
        };
    }, []);

    const handleSignIn = useCallback(async () => {
        try {
            if (initialAuthToken) {
                await signInWithCustomToken(auth, initialAuthToken);
            } else {
                await signInAnonymously(auth);
            }
        } catch (e) {
            console.error("Auth error:", e);
            setError("Authentication mein galti ho gayi. Kripya dobara try karein.");
        }
    }, []);

    // --- Profile Management (Official URL Store) ---
    const loadUserProfile = useCallback(async (uid) => {
        try {
            const profileDocRef = doc(db, `artifacts/${appId}/users/${uid}/private/profile`);
            const docSnap = await getDoc(profileDocRef);
            if (docSnap.exists()) {
                const url = docSnap.data().officialChannelUrl || '';
                setUserOfficialUrl(url);
            } else {
                await setDoc(profileDocRef, { 
                    userId: uid, 
                    officialChannelUrl: '' 
                });
            }
        } catch (e) {
            console.error("Error loading user profile:", e);
        }
    }, []);

    const saveOfficialUrl = async (url) => {
        if (!userId) return false;
        const profileDocRef = doc(db, `artifacts/${appId}/users/${userId}/private/profile`);
        try {
            await setDoc(profileDocRef, { officialChannelUrl: url }, { merge: true });
            setUserOfficialUrl(url);
            return true;
        } catch (e) {
            console.error("Error saving official URL:", e);
            return false;
        }
    };

    // --- Data Listener (Posts) ---
    useEffect(() => {
        if (!isAuthReady || !userId) return;

        const postsCollectionRef = collection(db, `artifacts/${appId}/public/data/posts`);
        const q = query(postsCollectionRef);

        const unsubscribe = onSnapshot(q, (snapshot) => {
            const fetchedPosts = [];
            snapshot.forEach(doc => {
                fetchedPosts.push({ id: doc.id, ...doc.data() });
            });
            // Newest posts first
            fetchedPosts.sort((a, b) => (b.timestamp?.seconds || 0) - (a.timestamp?.seconds || 0));
            setPosts(fetchedPosts);
        }, (e) => {
            console.error("Error listening to posts:", e);
            setError("Videos load karne mein galti ho gayi.");
        });

        return () => unsubscribe();
    }, [isAuthReady, userId]);

    // --- Handlers ---
    const handlePostSubmit = async (e) => {
        e.preventDefault();
        
        // Validation
        if (!postTitle || !postVideoUrl || !postDescription || !userOfficialUrl) {
            setError("Kripya sabhi jaankari aur Official Channel URL bharein.");
            return;
        }
        
        if (!getYoutubeVideoId(postVideoUrl)) {
             setError("Kripya ek valid YouTube Video URL daalein.");
             return;
        }
        
        setIsPosting(true);
        setError(null);

        try {
            const isUrlSaved = await saveOfficialUrl(userOfficialUrl);
            if (!isUrlSaved) throw new Error("Official URL save nahi ho paya.");
            
            const postsCollectionRef = collection(db, `artifacts/${appId}/public/data/posts`);

            await addDoc(postsCollectionRef, {
                title: postTitle,
                description: postDescription,
                videoUrl: postVideoUrl,
                creatorId: userId,
                officialChannelUrl: userOfficialUrl,
                timestamp: serverTimestamp(),
            });

            // Reset form
            setPostTitle('');
            setPostDescription('');
            setPostVideoUrl('');
            setShowModal(false);

        } catch (e) {
            console.error("Post error:", e);
            setError("Post daalne mein galti ho gayi.");
        } finally {
            setIsPosting(false);
        }
    };
    
    const handleOfficialUrlClick = (url) => {
        if (window && url) {
            // Open in a new tab with subscribe confirmation
            window.open(url.includes('?') ? `${url}&sub_confirmation=1` : `${url}/?sub_confirmation=1`, '_blank');
        }
    }

    if (isLoading) {
        return (
            <div className="flex items-center justify-center min-h-screen bg-gray-900">
                <Loader2 className="w-12 h-12 animate-spin text-red-600" />
                <p className="ml-4 text-white text-lg">Loading Creator Hub...</p>
            </div>
        );
    }
    
    const shortUserIdDisplay = userId ? userId.substring(0, 10) : 'Guest';

    return (
        <div className="min-h-screen bg-gray-100 p-4 sm:p-8">
            {/* Custom CSS animations ke liye style tag ko theek kiya gaya */}
            <style>{`
                /* Global custom animations */
                @keyframes fadeIn {
                    from { opacity: 0; }
                    to { opacity: 1; }
                }
                @keyframes slideUp {
                    from { transform: translateY(50px); opacity: 0; }
                    to { transform: translateY(0); opacity: 1; }
                }
                .animate-fadeIn { animation: fadeIn 0.5s ease-out; }
                .animate-slideUp { animation: slideUp 0.7s ease-out; }
            `}</style>
            
            {showWelcome && <WelcomeBanner onClose={() => setShowWelcome(false)} />}

            <div className={`max-w-6xl mx-auto transition-opacity duration-500 ${showWelcome ? 'opacity-30' : 'opacity-100'}`}>
                {/* Header and User Info (YouTube style dark background) */}
                <header className="mb-8 bg-gray-900 text-white p-6 rounded-xl shadow-2xl shadow-gray-900/50">
                    <h1 className="text-3xl font-extrabold flex items-center">
                        <YoutubeLogo className="w-8 h-8 mr-3 text-red-600" />
                        Creator Connect Hub
                    </h1>
                    <p className="mt-2 text-gray-400">
                        Ek doosre ke videos share karein, aur official YouTube channels par subscribe karein.
                    </p>
                    <div className="mt-4 flex flex-col sm:flex-row items-start sm:items-center justify-between pt-4 border-t border-gray-700">
                        <div className="text-sm font-medium text-gray-500 mb-4 sm:mb-0">
                            Aapki ID: <span className="font-mono text-gray-200">{shortUserIdDisplay}</span>
                        </div>
                        <button
                            onClick={() => setShowModal(true)}
                            className="flex items-center space-x-2 px-5 py-2.5 bg-red-600 text-white font-bold rounded-full shadow-lg shadow-red-500/50 hover:bg-red-700 transition duration-150 transform hover:scale-[1.05] focus:outline-none focus:ring-4 focus:ring-red-400"
                        >
                            <Plus className="w-5 h-5" />
                            <span>Naya Video Share Karein</span>
                        </button>
                    </div>
                </header>

                {/* Content Grid */}
                <main className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6 animate-fadeIn">
                    {posts.length > 0 ? (
                        posts.map(post => (
                            <PostCard 
                                key={post.id} 
                                post={post} 
                                onOfficialUrlClick={handleOfficialUrlClick}
                            />
                        ))
                    ) : (
                        <div className="md:col-span-2 lg:col-span-3 text-center p-12 bg-white rounded-xl shadow-lg border-2 border-dashed border-gray-300">
                            <Send className="w-12 h-12 mx-auto text-gray-400 mb-4" />
                            <h2 className="text-xl font-semibold text-gray-700">Abhi koi videos nahi hain.</h2>
                            <p className="text-gray-500">Pehla video share karke community shuru karein!</p>
                        </div>
                    )}
                </main>
                
                {/* Error Display */}
                {error && (
                    <div className="fixed bottom-4 right-4 bg-red-600 text-white p-4 rounded-lg shadow.