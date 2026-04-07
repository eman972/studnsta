# Frontend Implementation Guide
## Class/Board Structure Removed - Subject/Topic/Tags Implementation

## 1. Authentication Components

### Login.js Updates
```javascript
// REMOVE these state variables:
const [userClass, setUserClass] = useState("");
const [board, setBoard] = useState("");

// REMOVE these form fields:
<select value={userClass} onChange={(e) => setUserClass(e.target.value)}>
  <option value="">Select Class</option>
  <option value="9th">9th Grade</option>
  <option value="10th">10th Grade</option>
</select>

<select value={board} onChange={(e) => setBoard(e.target.value)}>
  <option value="">Select Board</option>
  <option value="BISERWP">BISERWP</option>
  <option value="FBISE">FBISE</option>
</select>

// UPDATE login request:
const res = await loginUser({ email, password }); // Remove class, board
```

### Register.js Updates
```javascript
// REMOVE class and board fields from registration form
// UPDATE registration request:
const res = await registerUser({ name, email, password, role, staffId }); // Remove class, board
```

### User Profile Components
```javascript
// REMOVE class/board display:
<div>
  <p>Class: {user.class}</p>  // REMOVE
  <p>Board: {user.board}</p>  // REMOVE
</div>

// UPDATE profile update form:
const { name, email, bio, tagline, activeNote } = formData; // Remove class, board
```

## 2. Content Creation Forms

### Paper Upload Form (PaperUpload.js)
```javascript
// OLD state:
const [formData, setFormData] = useState({
  title: "",
  description: "",
  subject: "",
  class: "",      // REMOVE
  board: "",      // REMOVE
  chapter: "",    // REMOVE
  year: "",
  paperType: ""
});

// NEW state:
const [formData, setFormData] = useState({
  title: "",
  description: "",
  subject: "",
  topic: "",      // NEW
  year: "",
  paperType: "",
  tags: []        // NEW
});

// REMOVE class/board/chapter form fields:
<select value={formData.class}> // REMOVE
<select value={formData.board}>  // REMOVE
<input type="text" value={formData.chapter} placeholder="Chapter" /> // REMOVE

// ADD new fields:
<input 
  type="text" 
  value={formData.topic} 
  onChange={(e) => setFormData({...formData, topic: e.target.value})}
  placeholder="Topic" 
  required 
/>

<TagInput 
  tags={formData.tags}
  onChange={(tags) => setFormData({...formData, tags})}
  placeholder="Add tags..."
/>

// UPDATE API call:
const res = await uploadPaper(formData); // Remove class, board, chapter
```

### Post Creation Form (CreatePost.js)
```javascript
// Similar changes as PaperUpload:
// REMOVE: class, board, chapter fields
// ADD: topic, tags fields
// UPDATE: API call
```

### Quiz Creation Form (CreateQuiz.js)
```javascript
// REMOVE class, board fields
// ADD topic, tags fields
const [quizData, setQuizData] = useState({
  title: "",
  description: "",
  subject: "",
  topic: "",      // NEW
  difficulty: "Medium",
  duration: 30,
  questions: [],
  tags: []        // NEW
});
```

### Question Creation Form (CreateQuestion.js) - NEW COMPONENT
```javascript
import { createQuestion } from '../services/questionService';

const CreateQuestion = () => {
  const [formData, setFormData] = useState({
    subject: "",
    topic: "",
    question: "",
    options: ["", "", "", ""],
    correctAnswer: "",
    difficulty: "medium",
    explanation: "",
    tags: []
  });

  const handleSubmit = async (e) => {
    e.preventDefault();
    try {
      await createQuestion(formData);
      // Handle success
    } catch (error) {
      // Handle error
    }
  };

  return (
    <form onSubmit={handleSubmit}>
      {/* Subject dropdown */}
      <select value={formData.subject} onChange={(e) => setFormData({...formData, subject: e.target.value})}>
        <option value="">Select Subject</option>
        <option value="Math">Mathematics</option>
        <option value="Physics">Physics</option>
        {/* Add other subjects */}
      </select>

      {/* Topic input */}
      <input 
        type="text" 
        value={formData.topic}
        onChange={(e) => setFormData({...formData, topic: e.target.value})}
        placeholder="Topic"
        required
      />

      {/* Question text */}
      <textarea 
        value={formData.question}
        onChange={(e) => setFormData({...formData, question: e.target.value})}
        placeholder="Question text"
        required
      />

      {/* Options */}
      {formData.options.map((option, index) => (
        <input 
          key={index}
          type="text"
          value={option}
          onChange={(e) => {
            const newOptions = [...formData.options];
            newOptions[index] = e.target.value;
            setFormData({...formData, options: newOptions});
          }}
          placeholder={`Option ${index + 1}`}
          required
        />
      ))}

      {/* Correct Answer */}
      <select 
        value={formData.correctAnswer}
        onChange={(e) => setFormData({...formData, correctAnswer: e.target.value})}
        required
      >
        <option value="">Select Correct Answer</option>
        {formData.options.map((option, index) => (
          <option key={index} value={option}>{option}</option>
        ))}
      </select>

      {/* Difficulty */}
      <select 
        value={formData.difficulty}
        onChange={(e) => setFormData({...formData, difficulty: e.target.value})}
      >
        <option value="easy">Easy</option>
        <option value="medium">Medium</option>
        <option value="hard">Hard</option>
      </select>

      {/* Explanation */}
      <textarea 
        value={formData.explanation}
        onChange={(e) => setFormData({...formData, explanation: e.target.value})}
        placeholder="Explanation (optional)"
      />

      {/* Tags */}
      <TagInput 
        tags={formData.tags}
        onChange={(tags) => setFormData({...formData, tags})}
        placeholder="Add tags..."
      />

      <button type="submit">Create Question</button>
    </form>
  );
};
```

## 3. Filter Components

### TopicFilter.js - NEW COMPONENT
```javascript
const TopicFilter = ({ subject, onTopicChange, selectedTopic }) => {
  const [topics, setTopics] = useState([]);
  const [loading, setLoading] = useState(false);

  useEffect(() => {
    if (subject) {
      fetchTopics();
    }
  }, [subject]);

  const fetchTopics = async () => {
    setLoading(true);
    try {
      // Fetch topics for the selected subject
      const response = await getTopicsBySubject(subject);
      setTopics(response.topics);
    } catch (error) {
      console.error('Error fetching topics:', error);
    } finally {
      setLoading(false);
    }
  };

  return (
    <div className="topic-filter">
      <label>Filter by Topic:</label>
      {loading ? (
        <select disabled>
          <option>Loading topics...</option>
        </select>
      ) : (
        <select 
          value={selectedTopic} 
          onChange={(e) => onTopicChange(e.target.value)}
        >
          <option value="">All Topics</option>
          {topics.map(topic => (
            <option key={topic} value={topic}>{topic}</option>
          ))}
        </select>
      )}
    </div>
  );
};
```

### TagsFilter.js - NEW COMPONENT
```javascript
const TagsFilter = ({ selectedTags, onTagsChange }) => {
  const [availableTags, setAvailableTags] = useState([]);
  const [loading, setLoading] = useState(false);

  useEffect(() => {
    fetchAvailableTags();
  }, []);

  const fetchAvailableTags = async () => {
    setLoading(true);
    try {
      const response = await getAvailableTags();
      setAvailableTags(response.tags);
    } catch (error) {
      console.error('Error fetching tags:', error);
    } finally {
      setLoading(false);
    }
  };

  const handleTagToggle = (tag) => {
    const newTags = selectedTags.includes(tag)
      ? selectedTags.filter(t => t !== tag)
      : [...selectedTags, tag];
    onTagsChange(newTags);
  };

  return (
    <div className="tags-filter">
      <label>Filter by Tags:</label>
      <div className="tags-container">
        {loading ? (
          <p>Loading tags...</p>
        ) : (
          availableTags.map(tag => (
            <label key={tag} className="tag-checkbox">
              <input 
                type="checkbox"
                checked={selectedTags.includes(tag)}
                onChange={() => handleTagToggle(tag)}
              />
              {tag}
            </label>
          ))
        )}
      </div>
    </div>
  );
};
```

### TagInput.js - NEW COMPONENT
```javascript
const TagInput = ({ tags, onChange, placeholder }) => {
  const [inputValue, setInputValue] = useState("");

  const handleKeyDown = (e) => {
    if (e.key === 'Enter' || e.key === ',') {
      e.preventDefault();
      const newTag = inputValue.trim();
      if (newTag && !tags.includes(newTag)) {
        onChange([...tags, newTag]);
        setInputValue("");
      }
    }
  };

  const removeTag = (tagToRemove) => {
    onChange(tags.filter(tag => tag !== tagToRemove));
  };

  return (
    <div className="tag-input">
      <div className="tags-display">
        {tags.map(tag => (
          <span key={tag} className="tag">
            {tag}
            <button onClick={() => removeTag(tag)}>&times;</button>
          </span>
        ))}
      </div>
      <input
        type="text"
        value={inputValue}
        onChange={(e) => setInputValue(e.target.value)}
        onKeyDown={handleKeyDown}
        placeholder={placeholder || "Add tags..."}
      />
    </div>
  );
};
```

## 4. Service Updates

### paperService.js
```javascript
// OLD:
export const getPapers = (filters) => API.get(`/papers?class=${filters.class}&board=${filters.board}&subject=${filters.subject}&chapter=${filters.chapter}`);

// NEW:
export const getPapers = (filters) => {
  const params = new URLSearchParams();
  if (filters.subject) params.append('subject', filters.subject);
  if (filters.topic) params.append('topic', filters.topic);
  if (filters.tags) params.append('tags', filters.tags.join(','));
  if (filters.paperType) params.append('paperType', filters.paperType);
  if (filters.year) params.append('year', filters.year);
  if (filters.search) params.append('search', filters.search);
  
  return API.get(`/papers?${params}`);
};

// OLD:
export const uploadPaper = (data) => API.post("/papers", data);

// NEW:
export const uploadPaper = (data) => API.post("/papers", {
  ...data,
  tags: Array.isArray(data.tags) ? data.tags : data.tags.split(',').map(t => t.trim())
});
```

### postService.js
```javascript
// Similar updates for posts
export const getPosts = (filters) => {
  const params = new URLSearchParams();
  if (filters.subject) params.append('subject', filters.subject);
  if (filters.topic) params.append('topic', filters.topic);
  if (filters.tags) params.append('tags', filters.tags.join(','));
  
  return API.get(`/posts?${params}`);
};

export const createPost = (data) => API.post("/posts", {
  ...data,
  tags: Array.isArray(data.tags) ? data.tags : data.tags.split(',').map(t => t.trim())
});
```

### quizService.js
```javascript
export const getQuizzes = (filters) => {
  const params = new URLSearchParams();
  if (filters.subject) params.append('subject', filters.subject);
  if (filters.topic) params.append('topic', filters.topic);
  if (filters.difficulty) params.append('difficulty', filters.difficulty);
  if (filters.tags) params.append('tags', filters.tags.join(','));
  
  return API.get(`/quizzes?${params}`);
};

export const createQuiz = (data) => API.post("/quizzes", {
  ...data,
  tags: Array.isArray(data.tags) ? data.tags : data.tags.split(',').map(t => t.trim())
});
```

### questionService.js - NEW SERVICE
```javascript
import axios from "axios";

const API = axios.create({
  baseURL: "http://localhost:5000/api/questions",
});

export const createQuestion = (data) => API.post("/", {
  ...data,
  tags: Array.isArray(data.tags) ? data.tags : data.tags.split(',').map(t => t.trim())
});

export const getAllQuestions = (filters) => {
  const params = new URLSearchParams();
  if (filters.subject) params.append('subject', filters.subject);
  if (filters.topic) params.append('topic', filters.topic);
  if (filters.difficulty) params.append('difficulty', filters.difficulty);
  if (filters.tags) params.append('tags', filters.tags.join(','));
  if (filters.search) params.append('search', filters.search);
  if (filters.page) params.append('page', filters.page);
  if (filters.limit) params.append('limit', filters.limit);
  
  return API.get(`/?${params}`);
};

export const getQuestionById = (id) => API.get(`/${id}`);

export const updateQuestion = (id, data) => API.put(`/${id}`, {
  ...data,
  tags: Array.isArray(data.tags) ? data.tags : data.tags.split(',').map(t => t.trim())
});

export const deleteQuestion = (id) => API.delete(`/${id}`);

export const getQuestionsBySubjectAndTopic = (subject, topic) => 
  API.get(`/subject/${subject}/topic/${topic}`);

export const getRandomQuestions = (filters) => {
  const params = new URLSearchParams();
  if (filters.count) params.append('count', filters.count);
  if (filters.subject) params.append('subject', filters.subject);
  if (filters.topic) params.append('topic', filters.topic);
  if (filters.difficulty) params.append('difficulty', filters.difficulty);
  if (filters.tags) params.append('tags', filters.tags.join(','));
  
  return API.get(`/random?${params}`);
};

export const getMyQuestions = (filters) => {
  const params = new URLSearchParams();
  if (filters.page) params.append('page', filters.page);
  if (filters.limit) params.append('limit', filters.limit);
  
  return API.get(`/my-questions?${params}`);
};

export const incrementUsage = (questionId) => API.patch(`/${questionId}/increment-usage`);
```

## 5. Display Components Updates

### PaperCard.js
```javascript
// REMOVE class/board display:
<span className="class">{paper.class} - {paper.board}</span> // REMOVE

// ADD topic and tags display:
<span className="topic">{paper.topic}</span>
<div className="tags">
  {paper.tags.map(tag => (
    <span key={tag} className="tag">{tag}</span>
  ))}
</div>
```

### PostCard.js
```javascript
// Similar updates - remove class/board, add topic/tags
```

### QuizCard.js
```javascript
// Similar updates - remove class/board, add topic/tags
```

## 6. Navigation and Routing Updates

### Navigation Components
```javascript
// REMOVE class-based navigation links
// ADD topic-based navigation
// UPDATE search functionality to include topics and tags
```

### Search Components
```javascript
// UPDATE search to include topics and tags in search results
const handleSearch = async (query) => {
  const results = await searchContent({
    search: query,
    includeTopics: true,
    includeTags: true
  });
  setSearchResults(results);
};
```

## 7. Migration Steps

1. **Update Authentication Components**
   - Remove class/board from Login/Register forms
   - Update user profile displays

2. **Create New Components**
   - TagInput component
   - TopicFilter component  
   - TagsFilter component
   - CreateQuestion component

3. **Update Existing Forms**
   - Paper upload form
   - Post creation form
   - Quiz creation form

4. **Update Service Files**
   - All API service files to use new query parameters
   - Create new questionService.js

5. **Update Display Components**
   - Remove class/board from cards
   - Add topic and tags display

6. **Test Integration**
   - Test all CRUD operations
   - Test filtering functionality
   - Test search functionality

This implementation provides a flexible, modern content management system that's much more scalable than the rigid class/board structure.
