import { NextResponse } from 'next/server';
import OpenAI from 'openai';

// Initialize OpenAI with your API Key
const openai = new OpenAI({
  apiKey: process.env.OPENAI_API_KEY,
});

export async function POST(req: Request) {
  try {
    const { businessType, platform, tone } = await req.json();

    // 1. Generate Text Content (Caption & Strategy)
    const textCompletion = await openai.chat.completions.create({
      model: "gpt-4o",
      messages: [
        {
          role: "system",
          content: "You are an expert Social Media Manager for small businesses."
        },
        {
          role: "user",
          content: `Create a ${platform} post for a ${businessType}. 
                    Tone: ${tone}. 
                    Include: 1. A catchy caption. 2. 5 high-reach hashtags. 3. A 15-second video script idea.`
        }
      ],
      response_format: { type: "text" } 
    });

    const aiText = textCompletion.choices[0].message.content;

    // 2. Generate the Visual Post (DALL-E 3)
    const imageGeneration = await openai.images.generate({
      model: "dall-e-3",
      prompt: `A professional commercial photograph for a ${businessType} social media ad. 
               Style: ${tone}, high resolution, clean composition, ready for ${platform}. 
               No text overlays.`,
      n: 1,
      size: "1024x1024",
    });

    const imageUrl = imageGeneration.data[0].url;

    // 3. Return Merged Data
    return NextResponse.json({
      success: true,
      content: aiText,
      image: imageUrl,
      suggestedSchedule: new Date(Date.now() + 86400000).toISOString() // Suggests posting in 24 hours
    });

  } catch (error: any) {
    console.error("Generation Error:", error);
    return NextResponse.json({ error: "Failed to generate content" }, { status: 500 });
  }
}
